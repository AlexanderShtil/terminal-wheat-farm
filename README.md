#include <iostream>
#include <windows.h>
#include <conio.h>
#include <string>

using namespace std;

void ClearScreen() {
    COORD coord = { 0,0 };
    SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), coord);
}
struct Warehouse {
    string name;
    int wheat;

};
struct Wheat_fild {
    string name;
    int storeage;
    int wheat;
    int wheat_per_sec;
    Warehouse* my_warehouse;
};



int main() {
    setlocale(LC_ALL, "Russian");

    Warehouse my_werehouse;
    my_werehouse.wheat = 0;
    
    Wheat_fild my_wheat_fild;
    my_wheat_fild.name = "Пшеничное поле";
    my_wheat_fild.wheat_per_sec = 1;
    my_wheat_fild.wheat = 0;
    my_wheat_fild.my_warehouse = &my_werehouse;

    int game_map[10][10]; // Пустая карта 10х10 
    int playerX = 4;
    int playerY = 4;

    for (int x = 0; x < 10; x++) {
        for (int y = 0; y < 10; y++) {
            game_map[x][y] = 0;
        }
    }

    int time_counter = 0;
    int wheat_field;
    int choise;

    cout << "1. Запуск игры " << endl;
    cin >> choise;

    

    bool isGameOn = true;
    system("cls");

    while (isGameOn) {
        ClearScreen();
        cout << "НА СКЛАДЕ ПШЕНИЦЫ: " << my_werehouse.wheat << " тонн." <<  endl;
        cout << "---------------------------------------------" << endl;
        cout << "Построить пшеничное поле 'e'. Построить мельницу 'r'. Убрать постройку 't' " << endl;
        
        for (int x = 0; x < 10; x++) {
            for (int y = 0; y < 10; y++) {

                
           
                // 1. Единый курсор 
                if (x == playerX && y == playerY) cout << "X ";
                else if (game_map[x][y] == 0) cout << ". ";
                else if (game_map[x][y] == 1) cout << "П "; 
                else if (game_map[x][y] == 2) cout << "M ";

            }
            cout << endl;
            
        }
        
        if (_kbhit()) { // умное считывание  игра не замерает 
            char key = _getch();
            //Движения курсора 
            if (key == 'w' && playerX > 0) playerX--;
            if (key == 's' && playerX < 9) playerX++;
            if (key == 'a' && playerY > 0) playerY--;
            if (key == 'd' && playerY < 9) playerY++;
            // строительство и снос постройки 
            if (key == 'e' && game_map[playerX][playerY] == 0) game_map[playerX][playerY] = 1;
            if (key == 'r' && game_map[playerX][playerY] == 0) game_map[playerX][playerY] = 2;
            if (key == 't') game_map[playerX][playerY] = 0;
        }
        Sleep(50);
        time_counter++;

        if (time_counter >= 20) {
            time_counter = 0; // Сброс таймера 

            for (int x = 0; x < 10; x++) {
                for (int y = 0; y < 10; y++) {
                    if (game_map[x][y] == 1) {
                        
                        my_wheat_fild.my_warehouse->wheat += my_wheat_fild.wheat_per_sec;
                        
                    }
                }
            }
        }
    } 

    return 0;
} 
    
