# ASCII table output 
    // Output this into 4 consecutive columns
    for(int i=0;i<64;i++){
        if(i==9 || i==10 || i==13 || i==8){
            cout << i+64*0 << "\t" << " " << "\t"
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

# ASCII art part 0

    #include <iostream>
    #include <time.h>
    using namespace std;
    const int ROW_SIZE = 9;
    const int COL_SIZE = 9;
    int main(int argc, char *argv[])
    {
        srand(time(NULL));
        //4. Create an 8x8 grid of points
        // where each cell contains its (row, column) index
        for(int row=0;row<ROW_SIZE;row=row+1){
            for(int col=0;col<COL_SIZE;col+=1){
                cout << "(" << row << "," << col << ") ";
            }
            cout << '\n';
        }
    
        for(int row=0;row<ROW_SIZE;row=row+1){
            for(int col=0;col<COL_SIZE;col+=1){
                if(rand()%2 == 1){
                    cout << "+";
                }
                else{
                    cout << '-';
                }
            }
            cout << endl;
        }
    
        for(int row=0;row<ROW_SIZE;row=row+1){
            for(int col=0;col<COL_SIZE;col+=1){
                if(col == row){
                    cout << "+";
                }
                else{
                    cout << " ";
                }
            }
            cout << '\n';
        }
    
        return 0;
    }
    
    //3.Create an 8x8 grid of numbers
    // where each cell contains its row index
    void part3(){
        for(int row=0;row<8;row=row+1){
            for(int col=0;col<8;col+=1){
                cout << row;
            }
            cout << '\n';
        }
    }
    //2.Create an 8x8 grid of numbers
    //where each cell contains its column index
    void part2(){
        for(int row=0;row<8;row=row+1){
            for(int col=0;col<8;col+=1){
                cout << col;
            }
            cout << '\n';
        }
    }
    
    void part1(){
        //1.Create an 8x8 grid of '+' signs.
        for(int row=0;row<8;row=row+1){
            for(int col=0;col<8;col+=1){
                cout << '+';
            }
            cout << '\n';
        }
    }

# ASCII word scramble starter code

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