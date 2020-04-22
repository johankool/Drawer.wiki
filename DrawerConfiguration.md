# DrawerConfiguration

``` swift
public struct DrawerConfiguration
```

## Initializers

### `init(gravity:initialOffset:allowedRange:adjustRange:isDraggable:isClosable:velocityTreshold:scrollView:)`

``` swift
public init(gravity: Gravity = .bottom, initialOffset: Offset = 0, allowedRange: ClosedRange<Offset>, adjustRange: ((Offset) -> Offset)? = nil, isDraggable: Bool = true, isClosable: Bool = false, velocityTreshold: CGFloat = 200, scrollView: UIScrollView? = nil)
```

### `init(gravity:offset:isDraggable:isClosable:)`

``` swift
public init(gravity: Gravity = .bottom, offset: Offset, isDraggable: Bool = true, isClosable: Bool = false)
```

## Properties

### `gravity`

Gravity determines on which side the drawer appears.

``` swift
let gravity: Gravity
```

### `initialOffset`

The initial offset for the drawer.

``` swift
let initialOffset: Offset
```

The offset is distance from the parent view at the side where the drawer is attached to the opposite side. For example, when `gravity` is `.bottom` it is the distance from the bottom of the parent view to the top of the drawer. Note that the size of the drawer may be different and could be partly offscreen.

### `allowedRange`

The range of offsets the drawer is allowed to have.

``` swift
var allowedRange: ClosedRange<Offset>
```

### `adjustRange`

Ability to adjust offset to enable snapping

``` swift
let adjustRange: ((Offset) -> Offset)?
```

### `isDraggable`

When `true` the drawer can be dragged to change its offset.

``` swift
var isDraggable: Bool
```

### `scrollView`

If the drawer contains a scrollview, provide it here so that can drag the drawer when scrolled to the top

``` swift
var scrollView: UIScrollView?
```

### `isClosable`

When `true` the drawer can be dragged closed. It will close if the offset is below half of the lower bound of the `allowedRange`.

``` swift
let isClosable: Bool
```

### `velocityTreshold`

Speed with which user has to swipe to trigger closing a drawer without dragging all the way

``` swift
let velocityTreshold: CGFloat
```
