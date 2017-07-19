# ASCII table code

    #include <iostream>
    
    using namespace std;
    
    int main(int argc, char *argv[])
    {
        int i;
        char chArray[64][4];
        char ch;
        cout << "i=" << i << endl
             << "ch="<< ch<< endl;
        cout << "The number of bytes in a char is "
             << sizeof(char) << '\n';
        cout << "The number of bytes in an int is "
             << sizeof(int) << endl;
    
        // Create a 4 column ASCII table
    
        for(i=0;i<64;i++){
            if(i==10 || i==9 || i==8||i==13){
                cout << i << "\t" << ' ' << "\t"
                     << i+64*1 << "\t" << (char)(i+64*1) << "\t"
                     << i+64*2 << "\t" << (char)(i+64*2) << "\t"
                     << i+64*3 << "\t" << (char)(i+64*3) << "\t"
                     << endl;
            }
            else{
                cout << i+64*0 << "\t" << (char)(i+64*0) << "\t"
                     << i+64*1 << "\t" << (char)(i+64*1) << "\t"
                     << i+64*2 << "\t" << (char)(i+64*2) << "\t"
                     << i+64*3 << "\t" << (char)(i+64*3) << "\t"
                     << endl;
            }
        }
        for(int row=0;row<64;row++){
            for(int col=0;col<4;col++){
                chArray[row][col]=(char)(row+64*col);
            }
        }
    
        for(int row=0;row<64;row++){
            for(int col=0;col<4;col++){
                cout << chArray[row][col] << '\t';
            }
            cout << endl;
        }
    
    
        return 0;
    }

# ASCII art starter code

    #include <iostream>
    
    using namespace std;
    const int ROW_SIZE = 9;
    const int COL_SIZE = 9;
    
    int main(int argc, char *argv[])
    {
        char grid[ROW_SIZE][COL_SIZE];
        int row,col;
    
    
    
        //1.Create an 9x9 grid of '+' signs.
        for(row=0;row<ROW_SIZE;row=row+1){
            for(col=0;col<COL_SIZE;col++){
                // odd columns
                if(col%2){
                    grid[row][col]=' ';
                }
                // even columns
                else{
                    grid[row][col]='+';
                }
                cout << '(' << row << ',' << col << ")\t";
            }
            cout << endl;
        }
    
        // Draw the grid
        for(row=0;row<ROW_SIZE;row=row+1){
            for(col=0;col<COL_SIZE;col++){
                cout << grid[row][col];
            }
            cout << endl;
        }
        //2.Create an 8x8 grid of numbers where each cell contains its column index
        //3.Create an 8x8 grid of numbers where each cell contains its row index
    
    
        return 0;
    }
