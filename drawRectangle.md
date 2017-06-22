## Prototype
    void drawRectangle(int, int);

## Definition
    void drawRectangle(int numRows, int numCols){
        for(int r=0; r<numRows; r++){
            for(int r=0; r<numRows; r++){
               cout << '*';
            }
            cout << endl;
        }
    }
## Example
    int main(){
        drawRectangle(4,10);
        return 0;
    }