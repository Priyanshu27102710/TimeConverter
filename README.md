[TimeConverter.cpp](https://github.com/user-attachments/files/28743556/TimeConverter.cpp)
#include<iostream>

using namespace std;

class TimeConverter
{

    public:

    void secondsToTime(int totalSeconds)
    {
        int hours = totalSeconds / 3600;
        int minutes = (totalSeconds % 3600) / 60;
        int seconds = totalSeconds % 60;

        cout << "HH:MM:SS => "<< hours << ":" << minutes << ":" << seconds << endl;
    }

    void timetoseconds(int hours, int minutes, int seconds)
    {

        int totalseconds = (hours * 3600) + (minutes *60) + seconds;
        cout << "Total seconds => " << totalseconds << endl;

    }


};

int main(){


    TimeConverter t;
    int choice;

    cout << "1 = convert seconds to HH:MM:SS"<< endl;
    cout << "2 = convert HH:MM:ss to seconsds" << endl;
    cout << "enter your choice = ";
    cin >> choice;

    if (choice == 1)
    {

        int seconds;
        cout << "enter total seconds = ";
        cin >> seconds;
        t.secondsToTime(seconds);

    }
    else if (choice == 2)
    {

            int hours, minutes, seconds;

            cout << "enter hours = ";
            cin >> hours;

            cout << "enter minutes = ";
            cin >> minutes;

            cout << "enter seconds = ";
            cin >> seconds;

            t.timetoseconds(hours, minutes, seconds);

        }
        else
        {
            cout << "invalid choice!" << endl;

        }
        

    return 0;
}
