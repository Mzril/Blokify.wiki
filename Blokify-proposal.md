### Background

The sliding-8 or sliding-15 puzzle, to which no real name has been given, is a popular puzzle originating from late 19th century. No one knows who the true inventor of this puzzle is, but it is widely though to have been Noyes Palmer Chapman, a postmaster in Canastota, New York. The goals of the game are to take shuffled pieces of 8 or 15 squares and rearrange them into the correct positions, using the "empty" or the "slider" positions in order to move the pieces around. 
 
This implementation will look to keep the fun and easily accessible gameplay of the original games, but add features like image capture to enhance the gameplay experience, as well as modes. (3x3, 4x4, vsAI)

### MVPs  

Users should be able to:

- [ ] Play a sliding 8/15 puzzle using default images.
- [ ] Take a photo using a webcam and map it to the canvas element and then use that image as the image sliding puzzle.
- [ ] (BONUS) Play vs an AI with various difficulty settings.

In addition, this project will include:

- [ ] An instructions tab that will open when clicked showing the simple instructions for the game.
- [ ] A production README

### Wireframes

The app consists of a canvas element (game board), a background, and some buttons on the screen for options and photos. The footer of the screen will hold my Github and LinkedIn page links. The instructions tab will be placed to the side (likely the left), and open when the ? button is clicked. WASD or the arrow keys or mouseClicks will control the sliding of the pieces. Buttons will include 3x3, 4x4, reset board, vs AI, Take Photo options.

### Architecture and Technologies

This project will be implemented with the following technologies:

- `JavaScript` for game logic.
- 'React' for DOMmanipulation.
- `navigator.getUserMedia` for webcam access and mapping that to an onscreen canvas element.
- `webpack` to bundle js files.

### Implementation Timeline

**Day 1**: Setup canvas, index.html, and webpack. Get the canvas element to at least display a video feed and be able to take an image. Set up the rest of the page accordingly to the wireframe.

- Try to get the HTML elements on the page placed well and intuitively.

-Start formatting game logic to take user images.

**Day 2**: Build the game logic, get stock images, and create the board and the sliding pieces logic complete.

- Board, sliding pieces. 
- Render the initial image and have it be able to be shuffled.
- Only pieces that are adjacent to the empty square respond to clicks or onKeyDowns.
- Implement 3x3 and 4v4 options.

**Day 3**: Create the AI, utilizing an A* algorithm.

- Have a 2nd "area" of the screen for the AI player if playing vs the AI.
- Cut off the trees at 31 moves for a 3v3, or 80 moves for a 4v4
- After finding the first path, do those moves in sequence, but cyclically, to give the illusion of playing normally.


