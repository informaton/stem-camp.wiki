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

## From AM class

    #include <iostream>
    #include <time.h>
    //#define ALPHABET_SIZE 50
    using namespace std;
    const int ROW_SIZE = 9;
    const int COL_SIZE = 9;
    const int ALPHABET_SIZE = 9;
    
    int main(int argc, char *argv[])
    {
        srand(time(NULL));
        int row, col;
        char alphabet[ROW_SIZE][COL_SIZE];
        // Create an 8x8 grid of points
        // where each cell contains its (row, column) index
        for(row=0;row<ROW_SIZE;row=row+1){
            for(col=0;col<COL_SIZE;col+=1){
                cout << "(" << row << "," << col << ") ";
            }
            cout << '\n';
        }
    
        for(row = 0; row<ROW_SIZE; row++){
            for(col=0; col< COL_SIZE;col++){
                alphabet[row][col]=(char)('A'+rand()%26);
            }
        }
    
        alphabet[0][1]='H';
        alphabet[0][2]='Y';
        alphabet[0][3]='A';
        alphabet[0][4]='T';
        alphabet[0][5]='T';
    
        for(row = 0; row<ROW_SIZE; row++){
            for(col=0; col< COL_SIZE;col++){
                cout << "  " << alphabet[row][col] << "   ";
            }
            cout << endl;
        }
    
    
        return 0;
    }
