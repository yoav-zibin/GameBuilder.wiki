[GameBuilder](https://yoav-zibin.github.io/GameBuilder/create) is an easy way of creating games that can be played on any GamePortal. To create a game, follow the steps below, in order:

- First, look up a board game on internet. Main requirements being that the game should be multiplayer.
- Now, collect the required graphics for the games. Mainly the image of board and images of all of game elements (card, dice etc.). Try to collect all of the images as PNGs and piece that have transparent background (so that they can be reused on other board). For time saving, try to check images already uploaded on Game builder by going in Create Element section, selecting standard elemen, clicking next and seeing the left sidebar. 
- First job is to upload all of the images (including the board) required for the game using the __Upload image__ section, it is pretty straight-forward to use and would through notifications in case upload failed with errors if any.
- Next job is the create elements out of the uploaded images. Select _Create Element__ section. See [this](https://github.com/yoav-zibin/FirebaseExample/blob/gh-pages/src/firebaseRulesGenerator.ts#L416) for an overview of what each element type is and its description. The file in the link should be your source reference for any kind of query about how firebase DB of game builder works. Also, you can check properties defined for each of the element type and use them accordingly.
	- Now, select the element type and edit the properties (make sure to enable draggable).
	- According to element type, select the images required and create the element.
- After that, we will create the game through Create Spec section. 
	- First step is to select a board from list of the boards and click next
	- Next screen will show the board with list of elements on the left side.
	- Drag and drop the elements from left scrollable section on the board. Make sure to place them on their proper initial position on the board. Elements once dragged onto a board game are called pieces. For more information see reference on pieces and how they work. 
	- Important thing to note is that each of the pieces that might be present in game at any point in play, should be present in initial scenario (thus, drag and drop all of the required pieces, drop ones that are not immediately required on the sides of the board).
	- Click next, once you are satisfied.
	- Review the spec generated (but shouldn't matter at this point of time as you will get to know the spec with time)
	- Do add wiki url for your game.
	- Add spec title and other stuff and click next.
	- Your game is built
- To edit a spec, select __Update Spec__ section, select your spec and then move or add pieces around and follow the procedure above
- To test a spec, select __Play Game__ section or use a Game Portal to play the game.

Some of the sections of GameBuilder might be slow in response, so bear with it for the moment. We will work towards making it better during the whole semester.