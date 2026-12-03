# Laravel wiring

The protocol core (`docs/`, `specs/`, `dev-journal/`) is stack-agnostic.
This folder wires it to Laravel: the gate commands, architecture tests that
enforce the doors, the authorization-matrix skeleton, and the smoke-test
checklist. Copy the examples into the app and adapt the namespaces; delete
this folder from the app repo once wired (or keep it as the record of how
the wiring was done).

## Gate commands

Per ticket:

```bash
php artisan test
vendor/bin/pint --test
```

Per feature and before merge:

```bash
php artisan test
vendor/bin/pint --test
vendor/bin/phpstan analyse
npm run build
```

CI (`.github/workflows/tests.yml`) runs the same gates. On day one, generate
the PHPStan baseline so the gate starts green and only new violations fail:

```bash
vendor/bin/phpstan analyse --generate-baseline
```

Shrink the baseline as debt is paid. Never grow it to silence a new error
without a recorded decision.

Useful composer scripts (merge into the app's `composer.json`):

```json
"scripts": {
    "test": [
        "@php artisan config:clear --ansi",
        "@php artisan test"
    ],
    "lint": "vendor/bin/pint --test",
    "analyse": "vendor/bin/phpstan analyse --no-progress",
    "gates": [
        "@lint",
        "@analyse",
        "@test"
    ]
}
```

## Architecture tests: doors, executable

Pest's architecture testing turns each door into a failing test when code
bypasses it. Place in `tests/Architecture/`. Adapt class names to your
doors; the shape is the point.

```php
<?php

// Door: authorization is server-side only. Components never gate data by
// checking roles inline; policies decide.
arch('components do not perform inline authorization checks')
    ->expect('App\Livewire')
    ->not->toUse(['Illuminate\Support\Facades\Gate'])
    ->ignoring('App\Livewire\Concerns\AuthorizesRequests'); // adapt or drop

// Door: money moves through the payment service only.
arch('only the payment service touches the payment provider')
    ->expect('Stripe')
    ->toOnlyBeUsedIn('App\Services\Payments');

// Door: storage goes through the storage service; no local disk paths in
// production code.
arch('uploads go through the storage service')
    ->expect('Illuminate\Support\Facades\Storage')
    ->toOnlyBeUsedIn('App\Services\Storage');

// Door: domain services stay framework-light and testable.
arch('services do not depend on HTTP layer')
    ->expect('App\Services')
    ->not->toUse(['Illuminate\Http\Request', 'App\Http']);

// Standing hygiene.
arch('no debug helpers in production code')
    ->expect(['dd', 'dump', 'ray'])
    ->not->toBeUsed();

arch('models use strict types and final where appropriate')
    ->expect('App\Models')
    ->toUseStrictTypes();
```

Rules for arch tests:

- One test per door, named for the door, with a comment naming the
  `docs/SECURITY.md` section it enforces.
- A new door is not done until its arch test exists (Freeze item).
- When an arch test blocks legitimate work, the fix is a contract change
  (update `03-contract.md`, reapprove), never a quiet `ignoring()`.

## Authorization matrix skeleton

Dataset-driven coverage of actor × resource state × action. Place in
`tests/Feature/AuthorizationMatrixTest.php` and grow it at every Freeze.

```php
<?php

use App\Models\User;
use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;

// Each row: [actor factory, resource state, route, expected status,
// restricted strings that must not appear in the response].
dataset('authorization matrix', [
    'guest cannot view private record' => [
        fn () => null,
        'private',
        fn ($record) => "/records/{$record->id}",
        403, // or 404 if the contract says no existence leak
        ['private title'],
    ],
    'stranger cannot view private record' => [
        fn () => User::factory()->create(),
        'private',
        fn ($record) => "/records/{$record->id}",
        403,
        ['private title'],
    ],
    'owner can view own record' => [
        fn ($record) => $record->owner,
        'private',
        fn ($record) => "/records/{$record->id}",
        200,
        [],
    ],
]);

test('authorization matrix', function ($actor, $state, $route, $status, $absent) {
    $record = makeRecordInState($state); // project helper, synthetic data
    $user = $actor($record);

    $response = $user ? actingAs($user)->get($route($record)) : get($route($record));

    $response->assertStatus($status);
    foreach ($absent as $string) {
        $response->assertDontSee($string);
    }
})->with('authorization matrix');
```

Every restricted operation in a feature contract adds its rows here before
the feature freezes.

## Fixtures: one definition

`04-fixtures.json` is canonical **or** the test helper is — never both
hand-written. Two supported shapes:

1. **JSON canonical:** a test helper loads the spec's `04-fixtures.json` and
   builds models from it (`tests/Fixtures/SpecFixtures.php` reading the
   active spec folder).
2. **Helper canonical:** factories/helpers build the scenarios, and the
   spec's `04-fixtures.json` is replaced by a pointer naming the helper and
   the scenario names.

Either way, adversarial cases (unauthorized actors, malformed inputs,
hostile domain states) are named scenarios, not afterthoughts.

## Smoke test

`smoke-test-checklist.md` in this folder is the template. Write your
critical path into it during adoption, run it after every merge to `main`,
and record the result in the spec's `08-retrospective.md`. Automate the path
as a browser journey (Testing Layer 5) once it stabilizes; until then, run
it by hand and paste the result as merge evidence.
