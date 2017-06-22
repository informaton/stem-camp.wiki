## Prototype
    void drawSquare(int);

## Definition
    void drawSquare(int sideLength){
        drawRectangle(sideLength, sideLength);
    }
## Example
Draws a 5x5 square.  

    #include <iostream.h>
    int main(){
        drawSquare(5); 
        return 0;
    }