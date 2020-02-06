> This will describe the problems, requirements and solution to implement the DAWG layout framework.

# Motivation

DAWG mimics the layout style of VS Code. Several of these components are fixed in size whereas several are adjustable, even collapsable. A generic framework that can be used to create these layouts is necessary for simplicity and maintainability (we might even be able to publish this to be used by other projects).

# Considerations

1. Must support window resizing.
2. Must support vertical and horizontal resizing with drag areas.
3. Must support embedded layouts.
4. Must have min and max sizes.
5. Must be collapsible if desired.

# Solution

The structure will be defined using a vue component called `Split`. The vue component will look something like this:
```typescript
interface Split {
  /**
  * The inital size.
  */
  initial?: number;
  /**
  * Whether the size of this is fixed.
  */
  fixed?: boolean;
  /**
  * Sets this as a lower priority when resizing.
  */
  keep?: boolean;
  /**
  * Direction to layout.
  */
  direction?: 'horizontal' | 'vertical';
  /**
  * Whether it is collapsible.
  */
  collapsible?: boolean;
  /**
  * The min size.
  */
  minSize?: number;
  /**
  * The max size.
  */
  maxSize?: number;
  /**
  * How many pixels based in min size to collapse.
  */
  collapsePixels?: number;

  onDidResize: (size: number) => void;
}
```

The component can then be used like this in a vue template:
```html
<template>
  <split direction="vertical">
    <split direction>
      <split>
      </split>
      <split>
      </split keep>
      <split>
      </split>
    </split>
    <split :initial="20" fixed>
    </split>
  </split>
</template>
```

All logic will be externalized to a `Split` class object for easy testing and modularization:
```typescript
class Split {
  /**
    * Should be called once on the root Split, once the tree has been fully 
    * constructed.
    */
  init(): void;
  /**
    * Collapses the Split. Does nothing if the Split is not collapsible or is 
    * already collapsed.
    */
  collapse(): void;
  /**
    * Un-collapses the Split. Does nothing if the Split is not collapsible or is 
    * already un-collapsed.
    */
  unCollapse(): void;
  /**
    * Used to construct the Split tree. Should ONLY be used before `init` is called.
    */
  setParent(parent: Split): void;
  /**
    * Resizes the Split by `px` pixels. Causes:
    * 1. Splits to the right/bottom to shrink if px is positive and grow if px is 
    *    negative.
    * 2. Splits to the left/top (including this Split) to grow if px is positive and 
    *    shrink if px is negative.
    */
  resize(px: number): void;
  /**
    * Registers a callback for when the height is resized.
    */
  onDidHeightResize(cb: (height: number) => void): void;
  /**
    * Registers a callback for when the width is resized.
    */
  onDidWidthResize(cb: (width: number) => void): void;
}
```

On mount (children will mount first), the `Split` components will add themselves to their parents.