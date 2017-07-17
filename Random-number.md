    #include <iostream>
    #include <time.h>
    using namespace std;

    int main(){
        srand(time(NULL));
        int myNumber = rand()%21;
        cout >> myNumber;
        return 0;
    }