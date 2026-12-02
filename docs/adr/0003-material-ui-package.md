# 0003 — Material comes from the `material_ui` package

- **Status:** Accepted
- **Date:** 2026-12-02
- **Issues:** —

## Decision

> **The package depends on `material_ui` for Material types and draws against
> its `Theme`, `ColorScheme` and ink surfaces. It never imports
> `package:flutter/material.dart`.**

## What it was decided on

Flutter deprecates the SDK `material` library in favour of the standalone
`material_ui` package (`package:flutter/material.dart` is reported deprecated
from Flutter 3.47). The two libraries are parallel copies: `material_ui.Material`
and `flutter/material.Material` are different classes with different private
render objects.

That split is not cosmetic. A widget built on SDK material asserts an SDK
`Material` ancestor at build time (`debugCheckHasMaterial`), so a consumer whose
app is themed with `material_ui` gets no ink surface at all. The failure is
visible: `_InkResponseStateWidget widgets require a Material widget ancestor
within the closest LookupBoundary`, and the checkbox is replaced by an error
widget. Screentide hit exactly that after a bulk import migration moved the
package's host wrapper to `material_ui` while the package itself still imported
SDK material.

Migrating the package is the canonical fix: one Material lineage on both sides
of the boundary. It also removes the consumer-side need for an SDK `Material`
wrapper, which is otherwise the only way to host the checkbox inside a
`material_ui` app.

## Cost

- The SDK floor rises with `material_ui`'s own (`flutter: >=3.47.0`,
  `dart: ^3.13.0`), so consumers on older frameworks stay on 0.3.3.
- Consumers must run a `material_ui` app for theming to reach the widgets; an
  SDK-material app is now the unsupported pairing.
- The import swap is mechanical and the package's own suite proves behaviour:
  120 tests pass unchanged on the other library.

## Decision type

A **derivation**. Flutter's deprecation settles the direction; the only choices
were the migration's shape (patch the package vs. wrap it per consumer), and
this record picks the one that keeps the boundary in one place.

## What this record does NOT cover

- **Registration on pub.dev.** This fork is consumed from git; publishing the
  SDK floor change upstream is a separate decision for the maintainer.
