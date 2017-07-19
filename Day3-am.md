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