# Waldo code

    #include <iostream>
    #include <time.h>
    #include <fstream>
    using namespace std;
    const int MAX_ROWS = 100;
    const int MAX_COLS = 100;
    const char *SAVE_FILENAME = "C:\\Users\\Student\\Desktop\\waldo.html";
    void addWord(char board[MAX_ROWS][MAX_COLS], int rows, int cols, const char * secret);
    void generateBoard(char board[MAX_ROWS][MAX_COLS], int rows, int cols);
    void drawBoard(char board[MAX_ROWS][MAX_COLS], int rows, int cols);
    bool createHTMLBoard(char board[MAX_ROWS][MAX_COLS], int rows, int cols);
    int main(int argc, char *argv[])
    {    
        srand(time(NULL));
        char board[MAX_ROWS][MAX_COLS];
        cout << "Welcome to Where is Waldo!\n\n" << endl;
    
        for(int i=0;i<argc;i++){
            cout << argv[i] << endl;
        }
        char str[10];
       // cin.getline(str,1,'\n');
        cout << "YOu entered " << str;
        int numRows = 20;
        int numCols = 30;
        numRows = 10;
        numCols = 10;
        generateBoard(board, numRows, numCols);
        addWord(board,numRows,numCols,"WALDO");
        drawBoard(board, numRows, numCols);
        if(createHTMLBoard(board,numRows,numCols)){
            cout << "Board saved to \ "<< SAVE_FILENAME << endl;
    
        }
        else{
            cout << "Could not create HTML file\n";
        }
    
        int grid[10][10];
        for(int r=0; r<10; r++){
            for(int c=0; c<10; c++){
                grid[r][c]=rand()%2;
            }
        }
    
        for(int r=0; r<10; r++){
            for(int c=0; c<10; c++){
                if(grid[r][c]==1){
                    cout << "+";
                }
                else{
                    cout << " ";
                }
            }
            cout << endl;
        }
        return 0;
    }
    
    bool createHTMLBoard(char board[MAX_ROWS][MAX_COLS], int rows, int cols){
        fstream htmlFile(SAVE_FILENAME,ios::out);
        if(htmlFile.is_open()){
            htmlFile << "<HTML>"
                     << "<style>"
                        "table, th, td {"
                            "border: 1px solid gray;"
                            "border-collapse:collapse;"
                            "padding: 12px;"
                            "border-style: dotted;"
                            "font-size:12pt;"
                        "}"
                        "</style>"
                        "</head>"
                     << "<BODY>"
                     << "<H1>Where's Waldo?</H1>"
                     << "<table>";
    
            for(int r=0;r<rows;r++){
                htmlFile<<"<tr>";
                for(int c=0;c<cols;c++){
                    htmlFile << "<td>"<<board[r][c] << "</td>";
                }
                htmlFile << "</tr>";
            }
    
    
            htmlFile << "</table></BODY></HTML>";
    
            htmlFile.close();
            return true;
        }
        else{
            return false;
        }
    }
    
    void addWord(char board[MAX_ROWS][MAX_COLS], int rows, int cols, const char * secret){
        int hDirection = rand()%2, vDirection;
        if(hDirection){
            vDirection = rand()%2-1;
        }
        else{
            vDirection = 1;
        }
        int hStart = rand()%(cols-strlen(secret)-1);
        int vStart;
        if(vDirection==-1){
            // going up
            vStart = rand()%(rows-strlen(secret)-1)+strlen(secret);
        }
        else if(vDirection==1){
            // we are going down, so vStart can start too far down the matrix
            vStart = rand()%(rows-strlen(secret)-1);
        }
        else{
            // can be any row, because we are going straight across
            vStart = rand()%(rows-1);
        }
        for(int i=0;i<strlen(secret);i++){
            board[hStart][vStart] = (rand()%2)?toupper(secret[i]):tolower(secret[i]);
            hStart+=hDirection;
            vStart+=vDirection;
        }
        cout << "\n["<< hStart<< ","<< vStart << "]\n";
    
    }
    
    void generateBoard(char board[MAX_ROWS][MAX_COLS], int rows, int cols){
        for(int r=0;r<rows;r++){
            for(int c=0;c<cols;c++){
                board[r][c]=(char)(rand()%26+'A' + (rand()%2)*('a'-'A'));
            }
        }
    }
    
    void drawBoard(char board[MAX_ROWS][MAX_COLS], int rows, int cols){
        for(int r=0;r<rows;r++){
            cout << "\t";
            for(int c=0;c<cols;c++){
                cout << board[r][c] << " ";
            }
            cout << "\n";
        }
        cout << "\n\n\n";
    }
    
