## main.cpp
    #include <iostream>
    using namespace std;
    void createRandomBoard();
    void updateCounts();
    void updateBoard();
    int getBoardSize();
    int mainLoop();
    void drawBoard();

    int NUM_ROWS = 3;
    int NUM_COLS = 7;
    int MAX_ROWS_ALLOWED = 80;
    int MAX_COLS_ALLOWED = 65;
    int computers[MAX_ROWS_ALLOWED][MAX_COLS_ALLOWED];
    int neighborcounts[MAX_ROWS_ALLOWED][MAX_COLS_ALLOWED];
    
    int main(int argc, char *argv[])
    {
    if(argc>1){
        cout << "Sorry, I don't handle command line argument just yet" << endl;
        /*
        for(int i=0;i<argc;i++){
            cout << "Argument["<< i<<"] = " << argv[i] << endl;
        }
        */
    }
    else{
        // Starter interface
        char userInput;
        cout << "Welcome to the game of life!" << endl;
        while(mainLoop());
        cout << "Good bye";

    }
        return 0;
    }
## getBoardSize
    int getBoardSize(){
    // Get number of rows and number of columns from the user.
    NUM_ROWS = 0;
    NUM_COLS = 0;
    while(NUM_ROWS<3 || NUM_ROWS>=MAX_ROWS_ALLOWED ||
          NUM_COLS<3 || NUM_COLS>=MAX_COLS_ALLOWED){
        cout << "Please enter the number of rows and columns for your game." << endl;
        cout << "Rows? ";
        cin >> NUM_ROWS;
        cout << "Columns? ";
        cin >> NUM_COLS;
    }
    cout << "You want a " << NUM_ROWS << " x "
         << NUM_COLS << "board\n";
    return 1;
    }

## createRandomBoard
    void createRandomBoard(){

    for(int r=0;r<NUM_ROWS; r++){
        for(int c=0;c<NUM_COLS;c++){
            computers[r][c] = rand()%2;
        }
    }
    }

## updateCounts

    void updateCounts(){
    // Update the neighbor counts according to the neighbors.
    for(int r=0;r<NUM_ROWS; r++){
        for(int c=0;c<NUM_COLS;c++){
            neighborcounts[r][c] = neighborCounts(r,c);
        }
    }
    }

## drawBoard

    void drawBoard(){

    for(int r=0;r<NUM_ROWS; r++){
        cout << "Row " << r << "\t";
        for(int c=0;c<NUM_COLS;c++){
            if(computers[r][c]){
                cout << 'X';
            }
            else{
                cout << '-';
            }
        }
        cout << "\t";
        for(int c=0;c<NUM_COLS;c++){
            cout << neighborcounts[r][c];
        }
        cout << endl;
    }
    }

## neighborCounts
    int neighborCounts(int r, int c){
    int count = 0;
    if(r-1>0){
        if(c-1>0){        
            count += computers[r-1][c-1];
        }
        count += computers[r-1][c];
        if(c+1<NUM_COLS){
            count += computers[r-1][c+1];
        }
    }
    if(r+1<NUM_ROWS){
        if(c-1>0){
            count += computers[r+1][c-1];
        }
        count += computers[r+1][c];
        if(c+1<NUM_COLS){       
            count += computers[r+1][c+1];
        }
    }
    if(c-1>0){
        count += computers[r][c-1];
    }
    if(c+1<NUM_COLS){
        count += computers[r][c+1];
    }
    return count;
    }
## mainLoop
    int mainLoop(){
    char userInput;
    if(NUM_ROWS==0){
        cout << "What would you like to do?"  << endl;
        cout << "(r) Create a random board"  << endl <<
                "(x) Exit the game" << endl;
        cin >> userInput;
        if(userInput == 'r'){
           getBoardSize();
           createRandomBoard();
        }
        else if(userInput == 'x'){
            return 0;
        }
        else{
            cout << "Sorry, I didn't quite catch that." << endl;
        }
    }
    else{
      drawBoard();
      cout << "What would you like to do?"  << endl;
      cout << "(r) Create a new random board"  << endl <<
              "(x) Exit the game" << endl <<
              "(n) See the next iteration of life" << endl;

      cin >> userInput;
      if(userInput == 'r'){
         getBoardSize();
         createRandomBoard();
         updateCounts();
      }
      else if(userInput == 'x'){
          return 0;
      }
      else if(userInput == 'n'){
          updateBoard();
      }
      else{
          cout << "Sorry, I didn't quite catch that." << endl;
      }
    }
    return 1;
    }

## updateBoard
    void updateBoard(){
    updateCounts();
    for(int row=0;row<NUM_ROWS; row++){
        for(int col=0;col<NUM_COLS; col++){
            int curCount = neighborcounts[row][col];
            if(curCount<2 || curCount>3){
                computers[row][col]=0;
            }
            if(curCount==3){
                computers[row][col]=1;
            }
        }
    }
    }

## Streaming a file example

    char * fileName = "C:\\Users\\Student\\Desktop\\pm_class\\life2\\gameBoard.txt";
    fstream fileStream(fileName,ios::in);
    if(fileStream.is_open()){
        fileStream >> NUM_ROWS;
        fileStream >> NUM_COLS;
        char chIn;
        for(int r=0; r<NUM_ROWS; r++){
            for(int c=0; c<NUM_COLS; c++){
                fileStream >> chIn;
                if(ch=='X'){
                    board[r][c]=1;
                }
                else{
                    board[r][c]=0;
                }
            }
        }

        fileStream.close();
    }
