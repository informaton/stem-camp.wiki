    #include <iostream>
    // This is my first C++ program
    // Author: Hyatt Moore
    using namespace std;

    void hello(){
       cout << "Hi back!" << endl;
    }

    void giveAge(int age){
      cout << "Hello World! This is Hyatt I am "<<age<<" years old." << endl;
    }

    int getAge(){
       int age;
       cout << "How old are you? ";
       cin >> age;
       return age;
    }

    int main()
    {
       int myAge;
       int yourAge;
       myAge = 38;
       // give age
       giveAge(myAge);

       // get age
       yourAge = getAge();

       cout << "Wow!  That's great that you are " << yourAge
            << " years old." << endl;

       // Code how many years different myAge from yourAge
       cout << "We are " << abs(yourAge-myAge) << " years apart!\n";
       hello();
       return 0;
    }

