**Requires**: #include \<fstream\>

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