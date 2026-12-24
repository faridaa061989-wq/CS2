#include <iostream>
#include <string>
#include <vector>

// # стена, . пол, A и B точки, T и C зоны старта, @ игрок, * монета
int main() {
    std::vector<std::string> map = {
        "##############################",
        "#AAA....########.......#BBB..#",
        "#AAA....########..CCC..#BBB..#",
        "#.......................###..#",
        "###..#######....####.........#",
        "###..#######....########..####",
        "#.........##....########..####",
        "#..####...........###.....####",
        "#..####...####....###........#",
        "#.........####..........###..#",
        "#....###........####....###..#",
        "#....###..TTTT..####.........#",
        "##############################"
    };

    int x = 12, y = 11; // старт игрока
    char cmd;
    int score = 0, moves = 0;

    // монеты
    map[1][5] = map[1][25] = map[8][28] = map[9][1] = map[11][20] = '*';
    const int total = 5;

    while (true) {
        for (int row = 0; row < (int)map.size(); row++) {
            for (int col = 0; col < (int)map[row].size(); col++) {
                std::cout << (row == y && col == x ? '@' : map[row][col]);
            }
            std::cout << '\n';
        }

        std::cout << "Монеты: " << score << "/" << total << "  Ходы: " << moves << '\n';
        if (score == total) {
            std::cout << "Победа!\n";
            break;
        }

        std::cout << "w/a/s/d - ход, q - выход (потом Enter): ";
        if (!(std::cin >> cmd) || cmd == 'q') break;

        int nx = x, ny = y;
        if (cmd == 'w') ny--;
        if (cmd == 's') ny++;
        if (cmd == 'a') nx--;
        if (cmd == 'd') nx++;

        // в стену идти нельзя
        if (map[ny][nx] != '#') {
            x = nx;
            y = ny;
            if (cmd == 'w' || cmd == 'a' || cmd == 's' || cmd == 'd') moves++;
            if (map[y][x] == '*') {
                score++;
                map[y][x] = '.';
            }
        }
    }
}

