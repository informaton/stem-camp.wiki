> Note: The random number generator should be given a seed before running these functions
> in order to provide better random behavior.  See example.

## Prototype
    void drawRandomBoard(int, int);

## Definition
    void drawRandomBoard(int numRows, int numCols){
        
        for(int r=0; r<numRows; r++){
            for(int c=0; r<numCols; r++){
               if(rand()%2){
                   cout << '+';
               }
               else{
                   cout << "-";
               }
            }
            cout << endl;
        }
    }
## Example
    #include <iostream.h>
    #include <time.h>
    int main(){
        srand(time(NULL));
        drawRandomBoard(6,7);
        return 0;
    }