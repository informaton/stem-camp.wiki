# Part 1
    #include <iostream>
    // My hello world program
    // Author: 
    /*
        This is a chunk of
        comments over many lines
    */
    using namespace std;
    void greetings(int);
    // Prompt and retrieve an age from the user.
    int getAge();

    int main()
    {
        int myAge = 38;
        int age = 0;
        greetings(myAge);
        age = getAge();
        cout << "Wow we are "<< myAge-age <<" years apart!"  << endl;
        return 0;
    }
    // Alter this function so it returns an integer value -
    // the user's age as entered from the console input
    int getAge(){
        // Variable to store the age from the user
        int age;
        // Ask the user for their age with a prompt
        cout << "How old are you? ";
        // get the user input from the keyboard
        cin >> age;
        return age;
    }

    void greetings(int myAge)
    {
        cout << "Hello planet earth!  I am " << myAge << " years old" << endl;
    }

# Part 2
    #include <iostream>
    #include <time.h>
    // My hello world program
    // Author: Hyatt
    /*
        This is a chunk of
        comments over many lines
    */
    using namespace std;
    
    // Global variables
    const int MIN_AGE = 0;
    const int MAX_AGE = 120;
    
    void greetings(int);
    // Prompt and retrieve an age from the user.
    int getAge();
    
    int getRandomAge();
    int main()
    {
        /* initialize random seed: */
        srand(time(NULL));
    
        int myAge = 38;
        greetings(myAge);
        int age = getRandomAge();
        cout << "\tOh, you are " << age << " years old\n";
        //age = getAge();
    
        //cout << "Wow we are "<< abs(myAge-age) <<" years apart!"  << endl;
        //
        // case 1 age is older than myAge
        if(age>myAge){
            cout << "hEY!  You are "<< age-myAge << " years older than me!" << endl;
        }
        // case 2 age is younger than myAge
        else if(age<myAge){
            cout << "Oh, I'm " << myAge-age << " years younger than you.\n";
        }
        // case 3 myAge is the same as age
        else{
            cout << "We are the same age!!!\n";
        }
    
        return 0;
    }
    
    // use modulo division to get a number between 10 and 120
    int getRandomAge()
    {
        //return (rand()%111)+10;
        return rand()%(MAX_AGE+1-MIN_AGE)+MIN_AGE;
    }
    
    // Alter this function so it returns an integer value -
    // the user's age as entered from the console input
    int getAge(){
        // Variable to store the age from the user
        int age;
        // Ask the user for their age with a prompt
        cout << "How old are you? ";
        // get the user input from the keyboard
        cin >> age;
        return age;
    }
    
    void greetings(int myAge)
    {
        cout << "Hello planet earth!  I am " << myAge << " years old" << endl;
    }
    
    