# The idea
This game is mainly created for people with multiple sclerosis.  
It is a rehabilitation exercise masked as a game in order to entertain the person by doing the exercise.

# The game
Our game is called "Fruit hunter" and consists of picking fruit and avoid falling objects with a shopping cart without letting object fall.  

![cart](https://github.com/NameNotFound-PCTO/Game/raw/main/images/carrelloRight.png) ![mela](https://github.com/NameNotFound-PCTO/Game/raw/main/images/mela.png) ![bomba](https://github.com/NameNotFound-PCTO/Game/raw/main/images/bomba.png)  

If the fruit hits the shopping cart the score increments by one else you lose a life point.  

![fungo1up](https://github.com/NameNotFound-PCTO/Game/raw/main/images/fungo1Up.png) ![stella](https://github.com/NameNotFound-PCTO/Game/raw/main/images/stella.png)  

These are two bonus objects.  

The green mushroom gives a life if their are fewer than 3, otherwise increases the score by one.  

If you take the star, it increases the score by three.
  
The game finishes when you get 30 points or when your life is zero.

# Movement of the shopping cart

To move the cart we used the colorDetection with OpenCV.  
As you can see in the photo below, we decided to use a blue object and the x coordinate (top-left corner) to be used to move it derives from its displacement.  
  
![colorDetection](https://github.com/NameNotFound-PCTO/Game/blob/main/code/color_dect_blue.jpeg)

# Graphics
All the objects in the game, backgrounds and buttons are pixelArt and have been hand-drawn with [Aseprite](https://www.aseprite.org).  

<img src="https://github.com/NameNotFound-PCTO/Game/raw/main/images/esempioMenu.png" witdh="250" height="250"/>  
<img src="https://github.com/NameNotFound-PCTO/Game/raw/main/images/esempioGame.png" witdh="250" height="250"/>  

![legenda](https://github.com/NameNotFound-PCTO/Game/raw/main/images/legenda.png)


# Audios
For the video game copyright-free sounds we used [Mixkit](https://mixkit.co/free-sound-effects/).  

For the background music we used a no copyright [song](https://www.youtube.com/watch?v=GEo1zya7FyA).

# Phases of the development
This is our's [diary](https://docs.google.com/spreadsheets/d/1IKrZzLCdeoGnLx94YwnKhaUu0OJg-5I0l6T1WXOWV70/edit?pli=1#gid=0).

# What we have learned

During this period we have learned how to work better as a team, known new technologies and new skills.

# Used technologies
The entire game was programmed in [Python](https://www.python.org/downloads/).  
![pythonLanguage](https://www.python.org/static/opengraph-icon-200x200.png)  
To make the game we used [Pygame](https://www.pygame.org/news).  
<img src="https://www.pygame.org/images/logo.png" witdh="250" height="250"/>  
To make the colorDetection we used [OpenCV](https://opencv.org/).  
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/OpenCV_Logo_with_text_svg_version.svg/1200px-OpenCV_Logo_with_text_svg_version.svg.png" height="250"/>
### _[Click here](https://github.com/NameNotFound-PCTO/Game/wiki) to return to home._