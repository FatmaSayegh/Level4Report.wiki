## Topic Switching. 

The Model of the program is defined like the code as shown belo.
As it can be seen it is meant to handle four differnt topics.

```Elm
type Model =
   Isomorphic ShapeTransition
   | MaxCut ShapeTransition
   | GraphColoring ColorDisplay
   | VertexCover VertexCoverDisplay
```

The topics are swithced from one to another by update function:
When the message is `ToggleTopic`, then the next topic is chosen.

```Elm
update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
      ToggleTopic ->
         case model of
            Isomorphic x ->
               ( MaxCut maxcutTransition, Cmd.none)
            MaxCut x ->
               (GraphColoring colorDisplay, Cmd.none)
            GraphColoring x ->
               ( VertexCover vertexCoverDisplay, Cmd.none)
            VertexCover x ->
               ( Isomorphic isomorphicTransition, Cmd.none)
```

The `ToggleTopic` message is triggered by the event of keyboard press 'n' as shown below.

```Elm
keyToMsg : String -> Msg
keyToMsg value =
    case String.uncons value of
        Just ( char, "" ) ->
            case (Char.isDigit char) of
               True ->
                  String.cons char "" |> String.toInt |> chooseVertexFromInt
               False ->
                  case char of
                     'r' ->
                         AnimationStartOver

                     'p' ->
                         AnimationToggle

                     'n' ->
                         ToggleTopic

                     'l' ->
                         MaxCutLine 
                     'w' ->
                         VertexNonColor
                     _ ->
                         Other
        _ ->
            Other
```
