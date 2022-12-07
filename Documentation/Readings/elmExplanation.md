# How Elm works?

This question may arrive in the mind of a curious functional programmer who wants
to know how, pure functions in elm can repond to the outside world and change it's state and what's is shown on the screen.

The answer to that question is that, core to any Elm application is the idea of the **Model**.

- A **Model** is defined as a type, which has placeholders for any data which may be useful to carry the state of the
 app.
 
- An **init** funcion of type Model defines an initial model.
 
- This initial model is taken in the by the view function which is reponsible for generating html elements for the webpage.
 
- There are various signals which may come from the webpage, like onClick, onTick (microsecond), etc, which should be
of the user defined type of **Msg**.

- These messages are handled by the **update** function which has two inputs, the message (of type Msg) and the model (of type Model). This function
outputs a new model, which in turn is used by view function to display the new state of affairs on the webpage.
