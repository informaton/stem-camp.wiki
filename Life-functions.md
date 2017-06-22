## main.cpp
    #include <iostream>
    using namespace std;
    void createRandomBoard();
    void updateCounts();
    void drawBoard();

    int NUM_ROWS = 3;
    int NUM_COLS = 7;
    int MAX_ROWS_ALLOWED = 80;
    int MAX_COLS_ALLOWED = 65;
    int computers[MAX_ROWS_ALLOWED][MAX_COLS_ALLOWED];
    int neighborcounts[MAX_ROWS_ALLOWED][MAX_COLS_ALLOWED];
    
    int main(int argc, char *argv[])
    {

        return 0;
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
            neighborcounts[r][c] = 0;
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

