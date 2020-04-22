# DrawerPresenting

``` swift
public protocol DrawerPresenting: class
```

## Inheritance

`class`

## Requirements

## openDrawer(\_:animated:)

``` swift
func openDrawer(_ drawer: DrawerPresentable, animated: Bool)
```

## closeDrawer(\_:animated:)

``` swift
func closeDrawer(_ drawer: DrawerPresentable, animated: Bool)
```

## changeDrawer(\_:offset:velocity:clamped:animated:)

``` swift
func changeDrawer(_ drawer: DrawerPresentable, offset: Offset, velocity: CGFloat, clamped: Bool, animated: Bool)
```

## willOpenDrawer(\_:)

``` swift
func willOpenDrawer(_ drawer: DrawerPresentable)
```

## didOpenDrawer(\_:)

``` swift
func didOpenDrawer(_ drawer: DrawerPresentable)
```

## willCloseDrawer(\_:)

``` swift
func willCloseDrawer(_ drawer: DrawerPresentable)
```

## didCloseDrawer(\_:)

``` swift
func didCloseDrawer(_ drawer: DrawerPresentable)
```

## didChangeSizeOfDrawer(\_:to:)

``` swift
func didChangeSizeOfDrawer(_ drawer: DrawerPresentable, to size: Size)
```
