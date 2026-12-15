<!--
SPDX-FileCopyrightText: 2026 Benoit Rolandeau <benoit.rolandeau@allcircuits.com>

SPDX-License-Identifier: LicenseRef-ALLCircuits-ACT-1.1
-->

# Flutter coding standards

Dart, Flutter and ACT-architecture conventions, reusable across ACT projects. Each rule has a stable
id (`RDx` for Dart, `RFLx` for Flutter and ACT architecture) so it can be cited in code review.
Project-specific conventions (the concrete manager list, app folder tree, routes) belong in a
per-project document that links here.

This standard overloads the global standards:
[global standards](coding-standards-global.md). First read
[coding standards](coding-standards.md) to understand how the standards apply and the override
mechanism.

This guide does **not** restate what the linter enforces. Follow standard
[Effective Dart](https://dart.dev/effective-dart) and
[Flutter style](https://docs.flutter.dev/) conventions, plus the `analysis_options.yaml` shared by
ACT-Flutter-Packages - configure them and let CI enforce them. The rules below cover only what a
linter cannot see: architectural decisions, ACT package usage, and conventions with more than one
reasonable option.

## Naming and files

### RD1 - Prefix project types with a project code

Prefix project-specific public types with a short project code (`Abc`, `Xyz`) to avoid collisions
once several ACT apps' packages are imported side by side.

```dart
class AbcConfigManager extends AbsUsualConfigManager { /* ... */ }
class AbcRoutesManager { /* ... */ }
```

### RD2 - Import only via `package:`

Use `package:` imports exclusively, never relative imports (`../..`). Import order within
`package:` imports is alphabetical and enforced by the linter (`directives_ordering`) - do not
hand-group imports by category.

### RD3 - Expose a barrel file, hide `src/`

A package/app exposes a single barrel file (`lib/<name>.dart`) that `export`s its public API;
implementation lives under a private `src/` folder not imported directly by consumers.

### RD22 - Put each public type in its own file

Each public class, mixin, enum and extension lives in its own file. Private types (`_Xxx`) that
only serve that public type may share its file. Typedefs are not concerned.

Three exceptions:

- The events of a BLoC share one file, `<feature>_events.dart` (RFL8, RFL22).
- A `sealed` class and all its subclasses share one file.
- A manager's builder stays in the manager's file (RFL16).

Splitting types never makes their private members public. When they use each other's private
members, make one type an `abstract interface class`, implemented by a private class in the file of
the other; when that isn't possible, annotate the members `@internal`.

### RD23 - Order class members by kind

Inside a class, mixin, enum or extension, declare members in this order, skipping absent groups:

1. `static const` fields
2. other static fields (`static final`, `static`)
3. static getters and setters
4. instance fields
5. instance getters and setters
6. constructors: the unnamed one first, `factory` or not, then the named ones, then the named
   `factory` ones
7. instance methods
8. static methods
9. the `props` getter of an `Equatable`
10. the methods releasing the object's resources: `close`, `dispose`, `disposeLifeCycle`

In the groups 1 to 5, 7 and 8, declare the public members first, then the protected ones, then the
private ones. A member is protected only when it is annotated `@protected` itself: an override
doesn't inherit the annotation.

Any other overridden member takes the place of its kind: `build`, `initLifeCycle` and `toString`
are public methods. `props` and the release methods stay at the end, in this order, even when
overridden. In an enum, the values come first.

## Dependencies

### RD24 - Order `pubspec.yaml` dependencies by origin

In `dependencies`, `dev_dependencies` and `dependency_overrides`, list the packages in these
groups, each sorted alphabetically:

1. the SDK packages (`sdk: flutter`)
2. the third-party packages
3. the ACT packages
4. the project's own packages

## Types, immutability, equality

### RD4 - Make models immutable and `Equatable`

Data models are `const` constructible, hold `final` fields, and extend `Equatable` for value-based
comparison.

```dart
class Product extends Equatable {
  final int id;
  final String name;

  const Product({required this.id, required this.name});

  @override
  List<Object?> get props => [id, name];
}
```

### RD25 - Initialize instance fields in the constructor

In a class, initialize every instance field whose value is known at construction in a generative
constructor, through an initializing formal (`this.x`) or the initializer list, never at its
declaration. When the class declares no constructor, declare one for this. A field whose value is
known only after construction follows RD10.

This rule overrides Effective Dart's "DO initialize fields at their declaration when possible".

### RD26 - Declare constructors in the class body

Declare the fields and the constructors of a class in its body, as RD23 and RD25 describe. Do not
use primary constructors, which declare them in the class header.

### RD30 - Annotate `@mustCallSuper` the overridable methods which must always run

A method meant to be overridden, whose body must run in every derived class, is annotated
`@mustCallSuper`, itself or through the method it overrides.

### RD5 - Keep `copyWith` parameters nullable, with a force flag for nullable fields

In every immutable class with a `copyWith` (models and BLoC states), every `copyWith` parameter is
nullable and defaults to the current value of its field. For each field whose declared type is
nullable (`Product? product`), `copyWith` also takes a `bool force<Field>Value = false` parameter,
declared right after the field's parameter: when it is `true`, `copyWith` applies the given value
even when it is `null`. A field with a non-nullable declared type has no force parameter.

### RD6 - Use `enum` for closed sets

Use an `enum` for any closed set of values instead of `String`/`int` constants.

### RD7 - Implement `toString()` on debuggable models

Implement `toString()` on models that can appear in logs or debug output.

## Null-safety and error handling

### RD8 - Return a `Result` instead of throwing

Fallible operations that can naturally fail (not a programming error) return a `Result` type from
`act_dart_result` (`Result`, `ResultWithStatus`, `ResultWithRequiredValue`) rather than throwing.

```dart
Future<ResultWithRequiredValue<CatalogErrorCode, List<Product>>> getProducts() async =>
    _catalogService.getAvailableProducts();
```

### RD9 - List `ok` first in status enums

A status enum used with a `Result` lists `ok` as its first value, so the enum's default (index 0)
is already a valid, successful state:

```dart
enum CatalogErrorCode { ok, timeout, serverUnavailable }
```

### RD10 - Use `late final` for deferred initialization

Use `late final` for fields whose value is known only after `initLifeCycle` (or an equivalent
async init step), not for values that could be computed eagerly.

### RD11 - Never propagate an error as an exception

An expected failure is a value (a `Result` or a status, see RD8), never an exception: no `throw`,
no `Future` completed with an error, no error emitted in a `Stream` (`addError`, `throw` in an
`async*`).

Throw only in these cases:

- at startup, when the app cannot work without what failed: in a manager's `initLifeCycle()`, in
  the creation or the instance getter of a singleton created at startup, or in a method called
  only at startup. The app then shows its fatal error page (RFL39);
- to fail fast on a development mistake that a correct program never triggers: an unsupported
  generic type, a route extra of the wrong type, an unimplemented stub. A failure that can happen
  at runtime (a denied permission, a disabled Bluetooth, a device not found) is never such a
  mistake;
- in the implementation of an interface defined by a third-party package, when its imposed
  signature leaves no other way to report a failure.

Every call to an API outside the ACT packages, the Dart and Flutter SDKs included, that can throw,
complete its `Future` with an error or emit an error in its `Stream`, is caught at the call, logged
and converted into a `Result` or a status.

For an operation publishing its progress, prefer returning its outcome as a `Result` and publishing
its progress on a separate stream.

### RD12 - Compose `Result`s with early returns

Compose chains of `Result`-returning calls with early returns on failure rather than nested `if`s:

```dart
final defaultProductIdResult = _sessionService.getDefaultProductId();
if (defaultProductIdResult.isError) {
  return ResultWithStatus(status: defaultProductIdResult.status);
}
```

### RD29 - Hold the loading and the outcome of an operation in an `AsyncCallStatus`

When a state or a model holds whether an asynchronous operation is running together with its
outcome (a value, a failure flag, an error status), it holds them in one field typed with
`AsyncCallStatus` from `act_dart_result`, or with a typedef or a subclass of it, instead of separate
fields.

### RD20 - Do not exit a `try` or `catch` block early

In a `try` statement with a `catch` clause, neither the `try` nor the `catch` block contains a
`return`, `break` or `continue`: store the outcome in a variable and return it after the statement.
`throw` and `rethrow` remain allowed.

```dart
// Avoid
try {
  final data = await sdk.fetch();
  return ResultWithStatus.ok(data);
} catch (e) {
  _logsHelper.e("Fetch failed: $e");
  return const ResultWithStatus(status: CatalogErrorCode.sdkError);
}

// Prefer
ResultWithStatus<CatalogErrorCode, Data> result;
try {
  final data = await sdk.fetch();
  result = ResultWithStatus.ok(data);
} catch (e) {
  _logsHelper.e("Fetch failed: $e");
  result = const ResultWithStatus(status: CatalogErrorCode.sdkError);
}

return result;
```

A `try`/`finally` without a `catch` clause, used only to release a resource (a mutex, a file), may
return from its `try` block:

```dart
await _mutex.acquire();
try {
  return await _readSharedState();
} finally {
  _mutex.release();
}
```

## Async, streams, resources

### RD13 - Never use `async void`

Never use `async void`, except when a signature must literally match `VoidCallback` (e.g.
`onPressed: () async { ... }`). Everywhere else, return `Future<void>` so the caller can `await`
and handle failures:

```dart
// Avoid - the caller can neither await nor catch a failure.
void loadData() async { await repo.fetch(); }

// Prefer
Future<void> loadData() async { await repo.fetch(); }
```

### RD31 - Store the result of an `await` in a final variable

Use an `await` expression only as a statement of its own, or as the whole value assigned to a
variable or returned. To use its result anywhere else (a condition, an operand, an argument, a
member access), first store it in a `final` local variable. When the `await` follows `&&`, `||` or
`??`, split the expression so that the `await` still runs only when the left side does not decide
the result.

```dart
// Avoid
if (await _deviceManager.isConnected()) { /* ... */ }
return ResultWithStatus.ok(await sdk.fetch());

// Prefer
final isConnected = await _deviceManager.isConnected();
if (isConnected) { /* ... */ }

final data = await sdk.fetch();
return ResultWithStatus.ok(data);
```

### RD21 - Return a `Future` from overridable value-providing methods

A method meant to be overridden (in an abstract class, an interface or a mixin) that provides a
value which could one day come from an external source (configuration, storage, a server) returns
a `Future<T>`, not a `FutureOr<T>`, even when its current implementations return a constant. Expose
such a value through a method, not a getter. A later switch to an asynchronous source then does not
break the API ([RG20](coding-standards-global.md#rg20---design-for-foreseeable-evolution)).

```dart
// Avoid
abstract class AbsDeviceInfo {
  /// Get the label displayed for this device.
  String getLabel();
}

// Prefer
abstract class AbsDeviceInfo {
  /// Get the label displayed for this device.
  Future<String> getLabel();
}
```

### RD14 - Use `ValueKeeperWithAndOnStream` for value + stream

Use `ValueKeeperWithAndOnStream` (or an equivalent `act_dart_value_keeper` type) when a value
needs both a current-value getter and a change stream, instead of hand-rolling a
`StreamController` plus a separate field.

### RD15 - Choose stream cardinality deliberately

Choose stream cardinality deliberately: a single-subscription stream for a one-consumer pipeline
(e.g. a service feeding one BLoC), a broadcast stream when several independent listeners must
observe the same events.

### RD27 - Subscribe with a documented method, not a closure

This rule applies to every class and mixin except widgets and their `State` classes.

Give a method of the class as a tear-off (its name without parentheses), never an anonymous function
or a local function, to:

- `Stream.listen`, for each of its `onData`, `onError` and `onDone` callbacks;
- `addListener` of a `Listenable` (`ChangeNotifier`, `ValueNotifier`, ...).

This method:

- is private and named `_on<Event>`, where `<Event>` describes what the source signals, such as
  `_onCatalogUpdated` or `_onConnectionLost`;
- has a doc comment stating what the class does when the source signals.

Remove a listener by giving the same tear-off to `removeListener`.

Two exceptions:

- When derived classes are meant to react to the event, the method is annotated `@protected` and
  named `on<Event>` instead. Its doc comment states that derived classes can override it.
- When the method needs a value the source does not pass, such as a loop variable, give an arrow
  function whose only expression is the call to the method, with the received parameters and the
  captured value as arguments. To remove a listener added this way, store the arrow function in a
  field and give that field to `removeListener`.

```dart
// Avoid
_subscriptions.add(_deviceService.statusStream.listen((status) { /* ... */ }));

// Prefer
@override
Future<void> initLifeCycle() async {
  await super.initLifeCycle();
  _subscriptions.add(_deviceService.statusStream.listen(_onStatusChanged));
  for (final device in _deviceService.devices) {
    _subscriptions.add(device.valueStream.listen((value) => _onDeviceValue(device.id, value)));
  }
}

/// Store the new device [status] and log a disconnection.
void _onStatusChanged(DeviceStatus status) { /* ... */ }

/// Save the [value] measured by the device [deviceId].
Future<void> _onDeviceValue(String deviceId, double value) async { /* ... */ }
```

### RD28 - Release resources in `disposeLifeCycle`

This rule applies to every class and mixin whose objects own resources to release: a native handle
or an object which has a release method. An object owns the resources it creates or opens.

Such a class:

- uses `MixinWithLifeCycleDispose` (`act_foundation`), or extends `AbsWithLifeCycle`
  (`act_dart_life_cycle`) when its objects are also initialized asynchronously;
- releases its resources in `disposeLifeCycle`, and calls `super.disposeLifeCycle()` last.

Such a mixin is declared `on MixinWithLifeCycleDispose` and overrides `disposeLifeCycle` the same
way.

Two exceptions:

- A method imposed by a framework or an external library keeps its name, such as `State.dispose` or
  `Bloc.close`.
- A method which does not end the life of the object keeps its own name, such as closing a
  connection which can be opened again.

## Documentation and generated code

### RD16 - Document every class and member, private ones included

Every class, method, getter, setter and field carries a `///` doc comment - **including private
(`_foo`) members and `@protected` ones**. A private helper still needs to state what it does and
why; visibility does not exempt it from documentation.

```dart
/// Resolve [productId] into a typed [Product].
///
/// Returns [CatalogErrorCode.ok] with the product when the id is known.
Future<ResultWithStatus<CatalogErrorCode, Product>> _resolveProduct(int productId) async {
  // ...
}
```

### RD17 - Document with an imperative verb

Document public APIs with `///` doc comments starting with an imperative verb (`Manager for...`,
`Get the...`), following [Effective Dart](https://dart.dev/effective-dart/documentation).

### RD18 - Reuse doc blocks with `{@template}`/`{@macro}`

Use `{@template <id>}...{@endtemplate}` for a doc block reused verbatim, and `{@macro <id>}` at
each reuse site, instead of copy-pasting the same comment:

```dart
/// {@macro act_life_cycle.MixinWithLifeCycle.initLifeCycle}
@override
Future<void> initLifeCycle() async { /* ... */ }
```

### RD19 - Keep generated code out of version control

All generated code (localization, FFI bindings, protobuf/gRPC stubs, JSON serialization, ...) is
emitted under a dedicated `generated/` folder, is never hand-edited, and is excluded from version
control (`.gitignore`).

## Widgets and composition

### RFL1 - Default to `StatelessWidget`

Default to `StatelessWidget`; reach for `StatefulWidget` only when the widget owns mutable,
non-BLoC state (animation controllers, text controllers, focus nodes).

### RFL2 - Extract sub-widgets, not builder methods

Extract a sub-widget rather than a private method returning `Widget`:

```dart
// Avoid - re-executed and re-allocated on every parent rebuild, no isolation.
Widget _buildHeader() => Text(title);

// Prefer - independently rebuildable, can be const, its own inspector node.
class _Header extends StatelessWidget {
  final String title;

  const _Header({required this.title});

  @override
  Widget build(BuildContext context) => Text(title);
}
```

### RFL3 - Split a `BlocProvider` entry widget from its `_View`

When a widget wraps a `BlocProvider`, split the public entry widget from a private
`_<WidgetName>View` that reads the BLoC and does the actual rendering:

```dart
class DashboardWidget extends StatelessWidget {
  const DashboardWidget({super.key});

  @override
  Widget build(BuildContext context) => BlocProvider(
    create: (_) => DashboardBloc(...),
    child: const _DashboardWidgetView(),
  );
}

class _DashboardWidgetView extends StatelessWidget {
  const _DashboardWidgetView();
  // ...
}
```

### RFL4 - Pass a `Key` only when identity matters

Pass a `Key` when a widget's identity must survive reordering or a rebuild that would otherwise
recreate its state (list items, `IndexedStack` children, `AnimatedList`). Declaring `super.key` on
public widget constructors is already enforced by the linter (`use_key_in_widget_constructors`) -
this rule is about when to actually pass one.

### RFL5 - Initialize `ScreenUtilInit` once, use `.w`/`.h`/`.sp` in widgets

For responsive layouts, initialize `ScreenUtilInit` once at the app root widget and use its
`.w`/`.h`/`.sp` extensions (or `LayoutBuilder` for structural breakpoints) in widgets; do not
hardcode logical pixel sizes.

### RFL40 - Make a widget of every repeated visual element

When a visual element appears more than once in the app's mockups, implement it as a dedicated
widget, never as a function returning a `Widget` (top-level function, static method or method, see
RFL2). Variants of the same element (another text, color or icon) are one widget taking parameters.
Visibility follows usage:

- an element repeated within a single file is a private widget (`_Xxx`) in that file;
- an element used by several files is a public widget in its own file (RD22) under `ui/widgets/`
  (RFL21).

### RFL43 - Import Material and Cupertino from `material_ui` and `cupertino_ui`

Build the UI with Material widgets, imported from `package:material_ui/material_ui.dart`. Import
Cupertino widgets, from `package:cupertino_ui/cupertino_ui.dart`, only for a widget that must look
like iOS on every platform: adaptive Material widgets such as `Scrollbar`, `Switch.adaptive` and
`CircularProgressIndicator.adaptive` already take the iOS look on iOS. A file that uses no Material
nor Cupertino widget imports `package:flutter/widgets.dart`, or `package:flutter/foundation.dart`
when it uses no widget at all.

Never import `package:flutter/material.dart` nor `package:flutter/cupertino.dart`. Their types
(`ThemeData`, `MaterialLocalizations`, ...) are distinct from the `material_ui` and `cupertino_ui`
ones and do not mix: an app and every package it uses import Material and Cupertino from
`material_ui` and `cupertino_ui`.

Declare `material_ui` in `pubspec.yaml` when a file imports it, and `cupertino_ui` only when a file
imports it: `material_ui` already depends on `cupertino_ui`.

## State management (BLoC)

### RFL6 - Do not cache `InheritedWidget` lookups

Do not cache the result of an `InheritedWidget` lookup (`Theme.of`, `MediaQuery.of`, `Tr.of`,
`context.read<T>()`) in a field or closure that outlives the current `build`; re-read it on every
build so changes (theme, locale, screen size) are picked up.

### RFL7 - Extend the ACT BLoC/state/event base classes

BLoCs extend `BlocForMixin<S>` from `act_flutter_utility` (not the raw `Bloc<Event, S>`), states
extend `BlocStateForMixin<S>`, events extend `BlocEventForMixin`.

### RFL8 - Model one event class per action

Model events as small, intention-revealing classes, one class per user or system action, rather
than a single event carrying a discriminant field. Each event extends `BlocEventForMixin`
directly:

```dart
class ItemSelectedEvent extends BlocEventForMixin {
  final int itemId;

  const ItemSelectedEvent({required this.itemId});

  @override
  List<Object?> get props => [...super.props, itemId];
}
```

### RFL9 - Give a state a full constructor and an `init` constructor

A state is immutable and has two constructors:

- the unnamed constructor, which takes every member as a `required` parameter;
- a named `init` constructor (`const` when possible), which sets the initial values. It takes
  `required` parameters only for the values known when the BLoC is created.

`init` is called only from the BLoC constructor, to give its initial state, and from the `init`
constructor of a derived state. To bring a state back to initial values later, the state exposes
a named copy method (RFL42).

### RFL10 - Register events via `registerMixinEvents`

Register event handlers by overriding `registerMixinEvents()` and calling `super` first (the base
class calls it from its constructor):

```dart
@override
void registerMixinEvents() {
  super.registerMixinEvents();
  on<ItemSelectedEvent>(_onItemSelectedEvent);
}
```

### RFL11 - Initialize a BLoC asynchronously with `MixinAsyncInitBloc`

For asynchronous initialization of a BLoC, mix in `MixinAsyncInitBloc<S>` and override
`initAsyncBloc({required emit})` (calling `super.initAsyncBloc()` first) instead of doing async
work in the constructor. Re-`add(const AsyncInitEvent())` to retry initialization if needed.

### RFL12 - Bridge external streams into `add(event)`

To bridge an external stream (a service or manager) into a BLoC, subscribe inside
`registerMixinEvents()` (RD27) with a method which translates each emission into
`add(SomeEvent(...))` - never mutate state directly from the listener callback:

```dart
@override
void registerMixinEvents() {
  super.registerMixinEvents();
  on<InitDashboardEvent>(_onInitDashboardEvent);
  _subscriptions.add(_catalogService.stream.listen(_onCatalogUpdated));
  add(const InitDashboardEvent());
}

/// Translate the [catalog] emitted by the catalog service into a [CatalogUpdatedEvent].
void _onCatalogUpdated(Catalog catalog) => add(CatalogUpdatedEvent(catalog));
```

### RFL13 - Factor cross-cutting behaviour into a mixin pair

Factor a cross-cutting BLoC behaviour into a pair of mixins - one for the event-handling side, one
for the state side - and compose them onto the concrete BLoC/state with `with`. Each mixin
registers its own events via `registerMixinEvents` and calls `super`:

```dart
mixin MixinPageWithOverlay<S extends BlocStateForMixin<S>> on BlocForMixin<S> {
  @override
  void registerMixinEvents() {
    super.registerMixinEvents();
    on<OverlayShownEvent>(_onOverlayShown);
  }
}

mixin MixinPageWithOverlayState<S extends MixinPageWithOverlayState<S>>
    on BlocStateForMixin<S> {
  bool get overlayDisplayed;
}

class MyPageBloc extends BlocForMixin<MyPageState> with MixinPageWithOverlay<MyPageState> {
  MyPageBloc() : super(const MyPageState.init());
}
```

### RFL41 - Keep only final members in a BLoC

Every instance field of a BLoC is `final` or `late final`. Data that changes over the BLoC's life
lives in its state: a `final` field holding a collection whose content changes breaks this rule
too. Only a field holding a resource the BLoC reassigns during its life (`StreamSubscription`,
`Timer`, `CancelableOperation`, ...) may be non-final.

### RFL42 - Update a state through named copy methods

A BLoC never calls `copyWith`, nor the generic copy method of a state mixin
(`copy<Mixin>State`). It calls a named copy method of the state, whose name starts with either:

- `copyWith<Intent>`, named after the change it makes, such as `copyWithLoadedUser(user: ...)`;
- `copyTo<WantedState>`, named after the state it leads to, such as `copyToLoadingState()`.

This method:

- takes the values of that change as `required` parameters;
- calls `copyWith` (or the mixin's generic copy method) and sets every field the change affects,
  including the `force<Field>Value` flags (RD5).

### RFL14 - Keep `createState()` free of logic

Keep `createState()` a one-line return of the `State` subclass; no logic (data fetching,
computation) belongs there.

## Application architecture

### RFL15 - Implement the three-phase manager lifecycle

Every manager extends `AbsWithLifeCycle` and implements the three-phase lifecycle:
`initLifeCycle()` (create services, load resources), `initAfterView(BuildContext)` (rare, needs a
`BuildContext`), `disposeLifeCycle()` (release resources). Always call `super` first/last as
appropriate.

### RFL16 - Define a manager's builder in the same file

Define a manager's builder (`class XxxBuilder extends AbsLifeCycleFactory<Xxx>`) in the same file
as the manager, right above it.

### RFL17 - Declare init ordering with `dependsOn()`

Declare inter-manager init ordering by overriding `dependsOn()` on the builder:

```dart
class OrderManagerBuilder extends AbsLifeCycleFactory<OrderManager> {
  const OrderManagerBuilder() : super(OrderManager.new);

  @override
  Iterable<Type> dependsOn() => [LoggerManager, ServerManager];
}
```

### RFL18 - Decompose a manager into services

Decompose a manager into **services** (one per sub-domain) rather than growing a single class.
Services extend a domain-specific abstract base (itself extending `AbsWithLifeCycle`) and receive
a sub-logger from their owning manager. Other managers reach a service through the owning
manager's DI-registered instance, not by registering the service itself:

```dart
class ServerManager extends AbsWithLifeCycle {
  late final CatalogService catalogService;
  // ...
}

// Elsewhere, another manager reaches the service through ServerManager:
final catalogService = globalGetIt().get<ServerManager>().catalogService;
```

### RFL19 - Retrieve managers via `globalGetIt()`

Retrieve any manager via `globalGetIt().get<ManagerType>()`; never call `GetIt.instance` directly.

### RFL20 - Start the app with `AbsUiGlobalManager` + `runActApp()`

The app's global manager extends `AbsUiGlobalManager`, registers every manager inside
`registerManagers()` using `registerManagerAsync<T>(const XxxBuilder())`, and is started from
`main()` with a single call. The managers initialize in the order their builders declare with
`dependsOn()`:

```dart
class AbcGlobalManager extends AbsUiGlobalManager {
  static AbcGlobalManager get instance {
    if (AbsGlobalManager.instance == null) {
      AbsGlobalManager.setInstance = AbcGlobalManager._create();
    }

    return AbsGlobalManager.instance! as AbcGlobalManager;
  }

  AbcGlobalManager._create() : super.create();

  @override
  Future<void> registerManagers() async {
    registerManagerAsync<AbcConfigManager>(const AbcConfigBuilder());
    registerManagerAsync<LoggerManager>(ExtDefaultLoggerBuilder<AbcConfigManager>());
    // ... one registerManagerAsync per manager
  }
}

Future<void> main() async => AbcGlobalManager.instance.runActApp(const MainApp());
```

### RFL21 - Organize `lib/` by concern

Organize `lib/` by concern, with these canonical top-level folders (omit unused ones):

```text
lib/
├── main.dart
├── constants/   # Theme, assets, business constants
├── generated/   # Auto-generated - do not edit (see RD19)
├── l10n/        # ARB translation source files
├── managers/    # Managers + their builders + services
├── models/      # Data models (Equatable)
├── types/       # Enums, exceptions, type aliases
└── ui/
    ├── main_app/  # MaterialApp root widget
    ├── pages/     # Page widgets, organized by feature
    └── widgets/   # Reusable widgets
```

### RFL22 - Colocate a BLoC's files with its widget

A widget built around a BLoC keeps its BLoC, event, state and widget files colocated in the same
feature folder: `<feature>_bloc.dart`, `<feature>_events.dart`, `<feature>_state.dart`,
`<feature>_widget.dart` (or `_page.dart`/`_ui.dart` for a page).

### RFL23 - Use consistent role suffixes for artifact names

Use these role suffixes consistently for artifact names (casing itself follows standard
Dart/Flutter rules):

| Role            | Suffix                                       | Example                |
| --------------- | -------------------------------------------- | ---------------------- |
| Manager builder | `<Manager>Builder`                           | `ServerManagerBuilder` |
| Service         | `<Domain>Service`                            | `CatalogService`       |
| BLoC            | `<Feature>Bloc`                              | `DashboardBloc`        |
| State           | `<Feature>State`                             | `DashboardState`       |
| Event           | `<Action>Event`                              | `ItemSelectedEvent`    |
| Page            | `<Feature>Page` in `<feature>_page.dart`     | `SettingsPage`         |
| Widget          | `<Feature>Widget` in `<feature>_widget.dart` | `DashboardWidget`      |

### RFL39 - Show a fatal error page via `UiFatalErrorManager`

Register `UiFatalErrorManager` (from `act_global_manager`) with a page builder so `runActApp()`
shows that page instead of crashing on a startup failure:

```dart
registerManagerAsync<UiFatalErrorManager>(
  UiFatalErrorBuilder((error) => FatalErrorPage(error: error)),
);
```

The page can show before the other managers are ready, so keep it self-contained (its own
`MaterialApp`, no routes or translations). Trigger it manually with `displayFatalErrorPage(error)`.

## Configuration and logging

### RFL24 - Never hardcode configuration values

No hardcoded configuration values in the codebase. Configuration extends
`AbsUsualConfigManager` and exposes each value as a `const ConfigVar<T>("path.to.value")`:

```dart
class AbcConfigManager extends AbsUsualConfigManager {
  final serverHostname = const ConfigVar<String>("server.hostname");
}
```

### RFL25 - Make every manager which logs depend on `LoggerManager`

A manager which logs declares `LoggerManager` in its builder's `dependsOn()`, so that it logs
through the configured loggers from its initialization on. The logger manager itself depends on the
config manager.

### RFL26 - One `LogsHelper` per class, built into a hierarchy

Each class that logs owns one `LogsHelper`, built from a `static const _loggerCategory` constant.
Build a logger hierarchy with `createSubLogger(subCategory: ...)` when a manager hands a sub-logger
to an owned service, instead of giving every service a flat top-level logger.

A class with a life cycle creates its `LogsHelper` in `initLifeCycle`, unless it may log before
being initialized; another class creates it in its constructor. Create it on first use only in an
abstract class an application may use before the logger manager is initialized.

A static method which takes an optional logger resolves it through a private
`static MixinActLogger _resolveLogger(MixinActLogger? logger)` of its class, which falls back on a
`LogsHelper` of the class.

### RFL27 - Respect log level intent

Respect log level intent: `d` for development-only detail, `i` for normal lifecycle events, `w`
for recoverable/unexpected situations, `e` for failures. Never use `print`.

## Routing

### RFL28 - Declare routes as `enum with MixinRoute`

Routes are declared as an `enum with MixinRoute`, carrying `parent`, `transition`, and
`screenOrientation` per route:

```dart
enum AbcRoute with MixinRoute {
  error,
  mainMenu,
  settings;
  // parent / transition / screenOrientation fields + constructor
}
```

### RFL29 - Map routes to pages in an `XxxRoutesHelper`

Map routes to pages in an `XxxRoutesHelper extends AbstractRoutesHelper<T>`, prefixed with the
project code like every project-specific type (RD1), registering each route with
`onPage(route, _createXxxPage)` in the constructor.

### RFL30 - Retrieve route extras with `checkAndCastExtra<T>`

Retrieve route extras with `checkAndCastExtra<T>(state)` instead of an unchecked cast, so a
wrong/missing extra fails with a clear error:

```dart
final pageInfo = checkAndCastExtra<ProductDetailsPageInfo>(state);
```

### RFL31 - Navigate only through the routes manager

Navigate exclusively through the app's routes manager
(`globalGetIt().get<XxxRoutesManager>().push(...)`/`.pop()`), never by constructing a route/path
manually and never by calling Flutter's `Navigator` directly (`Navigator.of(context)`,
`Navigator.push(...)`, `Navigator.pop(...)`). The routes manager is the single place that knows
how routes translate to pages, transitions, and orientation - bypassing it breaks that guarantee.

```dart
// Avoid - bypasses the routes manager.
Navigator.of(context).pushNamed('/settings');

// Prefer
globalGetIt().get<AbcRoutesManager>().push(AbcRoute.settings);
```

## Internationalization

### RFL32 - Keep user-facing strings in ARB files

All user-facing strings live in ARB files (`l10n/intl_<locale>.arb`); no literal user-visible
string in Dart code.

### RFL33 - Register the `material_ui` localization delegates

On the root `MaterialApp`, register `Tr.delegate`, the delegates of
`GlobalMaterialLocalizations.delegates` and `supportedLocales`. Import `GlobalMaterialLocalizations`
from `material_ui` (RFL43): its `delegates` list holds the Material, Cupertino and Widgets
delegates. `material_ui` already depends on `flutter_localizations`: neither declare nor import
`flutter_localizations`, whose delegates do not serve the `material_ui` widgets.

```dart
MaterialApp(
  localizationsDelegates: const [
    Tr.delegate,
    ...GlobalMaterialLocalizations.delegates,
  ],
  supportedLocales: Tr.delegate.supportedLocales,
  // ...
);
```

## Assets and themes

### RFL34 - Define the theme with a namespace-aliased import

Define the theme in `constants/theme_constants.dart` (or similar) as an `ActThemeModel`, imported
elsewhere with a namespace alias rather than star-imported, to keep call sites explicit about
origin:

```dart
import 'package:abc_app/constants/theme_constants.dart' as theme_constants;

final theme = theme_constants.appTheme;
```

## Security

### RFL35 - Route secrets through ACT auth/config packages, never local storage

Secrets, tokens, and other sensitive data never go through `SharedPreferences` or
`act_local_storage_manager`. Configuration values use `AbsUsualConfigManager` + `ConfigVar<T>`
(RFL24); authentication material uses `act_shared_auth` + `act_shared_auth_local_storage`,
`act_amplify_cognito`, `act_oauth2_core`/`act_oauth2_google`, or `act_jwt_utilities` as
appropriate. Call the relevant `clear()` explicitly on logout.

## Performance

### RFL36 - Cache values outside `build()`

Compute or cache values outside `build()` (e.g. in `initState`/BLoC state), not inline inside the
widget tree on every rebuild.

### RFL37 - Wrap expensive repaint subtrees in `RepaintBoundary`

Wrap a subtree that repaints independently and expensively (custom painters, animations) in a
`RepaintBoundary` so it does not force siblings to repaint.

### RFL38 - Use `ListView.builder` for non-trivial lists

Use `ListView.builder` (or another lazy builder) for any list whose length is not small and
fixed; never eagerly build a `Column` of many children inside a scroll view.

## Sources

- [Effective Dart](https://dart.dev/effective-dart)
- [Flutter documentation](https://docs.flutter.dev/)
- [flutter_bloc documentation](https://bloclibrary.dev/)
- [OWASP Mobile Application Security Verification Standard (MASVS)](https://mas.owasp.org/MASVS/)
- ACT-Flutter-Packages `analysis_options.yaml` and `act_flutter_utility`, `act_life_cycle`,
  `act_global_manager`, `act_dart_result`, `act_router_manager`, `act_config_manager`,
  `act_themes_manager` source.
