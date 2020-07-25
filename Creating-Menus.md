### Create the canvas
1. Create a new Canvas object in your scene. This will also automatically create an `EventSystem` object, which needs to be deleted.
1. Set the canvas' render mode to 'World Space'.
1. Set the canvas' scale to 0.01 across all axis, then change the Canvas Scaler script's Dynamic Pixels Per Unit value to 5.
1. You can now position and size the canvas how you want. Because of the scale, a width of 100 in-editor will be equal to 1m in-game.

### Creating buttons
1. In your canvas add a button normally. (Right click > UI > Button)
1. Position and size it how you want.
1. Add the 'Pointable Button' component to the button object. This also creates a Box Collider on your button.  
IMPORTANT: The collider is how H3 determines what you're pointing at so it's size must match the size of your button! (X/Y only, leave Z at 1)
1. In the inspector for the pointable button, assign the references to their matching components. The Button and Image references come from the button object and the Text reference comes from the text object created as a child to the button
1. Lastly, edit your button as you normally would in Unity.

### Everything else
Pretty much everything else is created as it would normally be in Unity.  
NOTE: Fonts are not currently copied over to Text objects.