## Topic Switching. 

At the highest level the program has to show a different topics
therefore the Model of the program also reflects that categorization.
Each data constructor of the type `Model` is named after a topic to be presented.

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
If the user keeps on pressing she will cycle from one topic to another.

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
