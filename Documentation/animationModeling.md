# Animation Modeling

An animation is modeled by
a record of type `ShapeTransition` which contains the following field.

- First graph called graphA.
- Second graph called graphB,
- A final grid, which the graphA will acquire the geometry of.
- A boolean field to know if the animation is paused or running.

```Elm
type alias ShapeTransition =
    { graphA : Graph -- Will remain static
    , graphB : Graph  -- Will move towards final Grid when animationOn is True
    , finalGrid : Grid 
    , animationOn : Bool
    , specialToken : Token
    }
```


As an example the `animateIsomorphicTransition` function takes in a msg, the state of animation
of type `ShapeTransition` and produces a new animation state of type `ShapeTransition`

```Elm
animateIsomorphicTransition : Msg -> ShapeTransition -> ShapeTransition
animateIsomorphicTransition msg shapeTransition =
   case msg of
       TimeDelta delta ->
           case shapeTransition.animationOn of
               True ->
                   executeShapeTransition shapeTransition
               False ->
                   shapeTransition
```

