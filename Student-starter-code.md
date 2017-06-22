## For Mylo
    void MyloStarterCode(){
    int nums[10];
    cout << "Please enter some numbers, 10 at most";
    int i = 0;
    while(i<10 && cin >> nums[i] ){
        i++;
    }
    cout << "You entered ";

    for(int j=0;j<i;j++){
        cout << nums[j] << " ";
    }
    }
