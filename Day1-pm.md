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