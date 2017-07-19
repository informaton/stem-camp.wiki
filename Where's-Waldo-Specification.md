# Specification

- The Where's Waldo game will generate a grid of scrambled letters with the word, 'Waldo' hidden inside it.

## Part 1
1. Create an 8x8 character array of random letters.  
1. Overwrite five consecutive cells (e.g. forward, backwards, up, down, diagonal, etc) with Waldo
1. Show the board.

## Part 2
1. Randomly change the position of 'Waldo'  (i.e. do not hard code it)
1. Randomly change the case of 'Waldo' (e.g. 'waLdO')

## Part 3
1. Create an interface and ask the user for
  - The word they want to hide.
  - The board size
  - If they want to quit.


## Extensions
1. Output your board to a file and tell the user where that file is.
1. Ask the user what file they want to save their board to.
1. Use HTML formatted tables to place your scrambled word in.

# Starter code

## main

    #include <iostream>
    // Include any additional libraries here

    // Place your function declarations here
    
    using namespace std;
    int main(int argc, char *argv[])
    {
        return 0;
    }
    // Define your previously declared functions here
