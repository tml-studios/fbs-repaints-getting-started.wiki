We should hide our wireframe layer UVW so it doesn't get visible ingame before we start exporting it to our game. Save the file as `repaint.png` somewhere so we can move it to another directory later on.

Open up Windows Explorer and navigate to your installation directory of Fernbus Simulator.
Navigate to `...\Fernbus\Content\Vehicles\MAN_LionsCoach\Repaints\` and create a new folder which identifies our repaint. I'm using `Tutorial` in this sample, create a file in this subdirectory Tutorial.repaintinfo which contains general data about our repaint.

The file is based on JSON and contains information like repaint name, author, description and information of our texture file. Open up the file with a text editor of your choice and paste the following snippet:

	{
		"repaintName": "<NAME OF YOUR REPAINT>",
		"author": "<AUTHOR>",
		"description": "<DESCRIPTION>",
		"TextureInfos": [
			{
				"MeshName": "Mesh",
				"MaterialName": "MAN_LC_Exterior_Lack",
				"ParameterName": "BaseTexture",
				"TextureFilename": "repaint.png"
			}
		]
	}

Change the values which contains `<>` (save it without the `<>` chars). Save your repaint info file and move your repaint texture (repaint.png) to the same directory where your repaint info file is currently stored.

Boot up the game and start testing your brand new repaint after setting up the whole directory and repaint files. You're able to change the repaint in the busses selection by hitting the Customize button. Save your selection and start your ride.

My sample looks like this in action:

![](http://www.tml-studios.de/forum/attachment/3990-20160909175140-1-jpg/)
![](http://www.tml-studios.de/forum/attachment/3991-20160909175152-1-jpg/)
![](http://www.tml-studios.de/forum/attachment/3989-20160909175134-1-jpg/)

You're able to edit your repaint file afterwards at anytime, restart your game to view the changes. 