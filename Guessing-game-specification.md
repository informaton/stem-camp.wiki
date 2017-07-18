# Specification

- This guessing game requires a secret number be generated randomly by the computer between 1 and 100.  
- The user is given instructions, prompted for their guess, and given feedback on their guess in relation to the secret number.

## Part 1
1. Generate a secret number randomly between 1 and 100.
1. Prompt the user to enter a valid number in that range.
1. Notify the user if they guessed correctly, too high, or too low.

## Part 2
1. Continue to prompt the user to enter a valid number until they get it correct.

## Part 3
1. Keep track of the number of guesses the user takes to guess correctly.
1. Notify the user how they did with a message corresponding to the number of guesses it took.

## Extensions
1.  Add an "easter egg".  If a certain number that only you know is entered, you win automatically with a special message.
1.  Prompt the user to give you the range of values to use (max and minimums)
1.  Tell the user how long it took them to solve the game, put the format in minutes and seconds.
1.  Create a bot that acts as the player.  Show the output for the bot's and how many times it took them to play.
1.  Create a simulator for your bot and have it run 1000 iterations.  Show the average number of times it took to find the number.
1.  Update the game to use floating point numbers (float).
1.  Submit your console output in HTML format.

# Starter code

## main

    #include <iostream>
    using namespace std;
    
    int main(int argc, char *argv[])
    {
        // 1. Introduce guessing game
    
        // 2. Generate a secret number (random number)
    
        // 3. Prompt the user to enter a guess between min and max number.
    
        // 4. Get the user's input/guess
    
        // 5. Evaluate/compare the guess to the secret number
    
        // 6. Tell the user how they did
    
    
        cout << "Hello World!" << endl;
        return 0;
    }
