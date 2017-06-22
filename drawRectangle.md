## Prototype
    void drawRectangle(int, int);

## Definition
    void drawRectangle(int numRows, int numCols){
        for(int r=0; r<numRows; r++){
            for(int c=0; r<numCols; r++){
               cout << '*';
            }
            cout << endl;
        }
    }
## Example
Draw a 4x10 rectangle of stars (*).

    #include <iostream.h>
    int main(){
        drawRectangle(4,10);
        return 0;
    }