# Solus-Tachyons Module Mixins

Mixins which can be used to generate Tachyons v4.12.x modules. Some minor changes include the removal of some IE hacks, and more accessible handling of lists.

As most modules involve very small declarations, these have been removed from the project going forward.

## Usage

Mixins are named after the classes in [solus-tachyons-sass](https://github.com/solus-css/solus-tachyons-sass) v0.2.0, and give the same declarations.

```scss
@use "path/to/solus-tachyons-sass-mixins" as *;

.card {
  @include pa-3; // padding: var(--spacing-medium)
  @include mt-n1; // margin-top: calc(-1 * var(--spacing-extra-small))
  @include w-50p; // width: 50%
  @include r-2; // border-radius: var(--r-2)
}
```

Most mixins use the Solus-Tachyons custom properties, so load those too:

```scss
@use "path/to/solus-tachyons-sass/scss/properties";
```

The old Tachyons names, such as `pa3`, `br2` and `nt1`, are gone. See the [list of renamed classes](https://github.com/solus-css/solus-tachyons-sass#class-names).
