#define NOMINMAX
#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>
#include <limits>
#include <algorithm>
#include <windows.h>

using namespace std;

const long long INF = 1e15;

int readInt(const string& prompt, int minVal, int maxVal) {
    int val;
    while (true) {
        cout << prompt;
        if (cin >> val && val >= minVal && val <= maxVal) {
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            return val;
        }
        cout << "Помилка вводу! Введіть ціле число в діапазоні [" << minVal << "; " << maxVal << "].\n";
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
}

bool readDistanceMatrix(int n, vector<vector<long long>>& dist, vector<vector<int>>& nextNode) {
    dist.assign(n, vector<long long>(n, INF));
    nextNode.assign(n, vector<int>(n, -1));

    cout << "\nВведіть рядки матриці відстаней (" << n << "x" << n << ").\n";
    cout << "Для позначення відсутності прямого ребра (нескінченності) використовуйте '00' або 'INF':\n";

    for (int i = 0; i < n; ++i) {
        while (true) {
            cout << "Рядок " << (i + 1) << ": ";
            string line;
            if (!getline(cin, line)) return false;
            stringstream ss(line);
            vector<string> tokens;
            string tok;
            while (ss >> tok) tokens.push_back(tok);

            if ((int)tokens.size() != n) {
                cout << "Помилка: очікується рівно " << n << " елементів у рядку (введено " << tokens.size() << "). Повторіть рядок.\n";
                continue;
            }

            bool rowValid = true;
            for (int j = 0; j < n; ++j) {
                if (tokens[j] == "00" || tokens[j] == "INF" || tokens[j] == "inf" || tokens[j] == "-") {
                    if (i == j) {
                        dist[i][j] = 0;
                    }
                    else {
                        dist[i][j] = INF;
                        nextNode[i][j] = -1;
                    }
                }
                else {
                    try {
                        size_t pos = 0;
                        long long w = stoll(tokens[j], &pos);
                        if (pos != tokens[j].size()) {
                            rowValid = false;
                            break;
                        }
                        if (i == j && w != 0) {
                            cout << "Попередження: діагональний елемент [" << (i + 1) << "][" << (j + 1) << "] встановлено в " << w << ".\n";
                        }
                        dist[i][j] = w;
                        if (i != j) nextNode[i][j] = j;
                    }
                    catch (...) {
                        rowValid = false;
                        break;
                    }
                }
            }

            if (!rowValid) {
                cout << "Помилка формату числа в рядку! Дозволені лише цілі числа або '00'/'INF'. Повторіть рядок.\n";
                continue;
            }
            break;
        }
    }
    return true;
}

bool floydWarshall(int n, vector<vector<long long>>& dist, vector<vector<int>>& nextNode) {
    for (int k = 0; k < n; ++k) {
        for (int i = 0; i < n; ++i) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; ++j) {
                if (dist[k][j] == INF) continue;
                if (dist[i][k] + dist[k][j] < dist[i][j]) {
                    dist[i][j] = dist[i][k] + dist[k][j];
                    nextNode[i][j] = nextNode[i][k];
                }
            }
        }
    }

    for (int i = 0; i < n; ++i) {
        if (dist[i][i] < 0) return false;
    }
    return true;
}

vector<int> getPath(int u, int v, const vector<vector<int>>& nextNode) {
    if (nextNode[u][v] == -1) return {};
    vector<int> path = { u + 1 };
    int curr = u;
    int guard = 0;
    int n = (int)nextNode.size();
    while (curr != v && guard <= n) {
        curr = nextNode[curr][v];
        if (curr == -1) return {};
        path.push_back(curr + 1);
        guard++;
    }
    return path;
}

void printAllPairsMatrices(int n, const vector<vector<long long>>& dist, const vector<vector<int>>& nextNode) {
    cout << "\n--- МАТРИЦЯ МІНІМАЛЬНИХ ВІДСТАНЕЙ (D) ---\n";
    cout << setw(6) << " ";
    for (int j = 0; j < n; ++j) cout << setw(7) << ("V" + to_string(j + 1));
    cout << "\n";

    for (int i = 0; i < n; ++i) {
        cout << setw(6) << ("V" + to_string(i + 1));
        for (int j = 0; j < n; ++j) {
            if (dist[i][j] >= INF / 2)
                cout << setw(7) << "INF";
            else
                cout << setw(7) << dist[i][j];
        }
        cout << "\n";
    }

    cout << "\n--- МАТРИЦЯ НАЙКОРОТШИХ ШЛЯХІВ (NEXT) ---\n";
    cout << setw(6) << " ";
    for (int j = 0; j < n; ++j) cout << setw(7) << ("V" + to_string(j + 1));
    cout << "\n";

    for (int i = 0; i < n; ++i) {
        cout << setw(6) << ("V" + to_string(i + 1));
        for (int j = 0; j < n; ++j) {
            if (nextNode[i][j] == -1)
                cout << setw(7) << "-";
            else
                cout << setw(7) << (nextNode[i][j] + 1);
        }
        cout << "\n";
    }
}

void loadPresetTest(int testId, int& n, vector<vector<long long>>& dist, vector<vector<int>>& nextNode) {
    vector<vector<long long>> raw;
    if (testId == 1) {
        n = 7;
        raw = {
            { 0,   INF, INF, INF, INF, INF, INF },
            { 1,   0,   -1,  5,   INF, INF, INF },
            { 2,   4,   0,   3,   INF, -2,  6 },
            { 7,   INF, 8,   0,   INF, INF, INF },
            { INF, 10,  INF, 11,  0,   INF, 9 },
            { 12,  INF, 13,  INF, 14,  0,   INF },
            { -5,  15,  INF, -6,  INF, 16,  0 }
        };
    }
    else {
        n = 7;
        raw = {
            { 0,   INF, 1,   INF, 3,   INF, 4 },
            { INF, 0,   INF, 5,   INF, INF, INF },
            { 2,   INF, 0,   INF, INF, -2,  6 },
            { 7,   INF, 8,   0,   INF, INF, INF },
            { INF, 10,  INF, 11,  0,   INF, 9 },
            { 12,  -3,  INF, 14,  13,  0,   INF },
            { INF, -1,  INF, INF, INF, INF, 0 }
        };
    }
    dist = raw;
    nextNode.assign(n, vector<int>(n, -1));
    for (int i = 0; i < n; ++i)
        for (int j = 0; j < n; ++j)
            if (i != j && dist[i][j] != INF)
                nextNode[i][j] = j;
}

int main() {
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);

    cout << "=====================================================================\n";
    cout << " Лабораторна робота №2 (Варіант №5) — Алгоритм Флойда-Уоршелла\n";
    cout << " Виконав: студент групи БІКС-25 Галицький Д. Р.\n";
    cout << "=====================================================================\n";

    while (true) {
        cout << "\nОберіть джерело вхідних даних:\n";
        cout << "  1 - Ввести матрицю відстаней вручну з клавіатури\n";
        cout << "  2 - Завантажити Тест 1 з Додатку 2 (7x7)\n";
        cout << "  3 - Завантажити Тест 2 з Додатку 2 (7x7)\n";
        cout << "  0 - Вихід з програми\n";

        int srcChoice = readInt("Ваш вибір: ", 0, 3);
        if (srcChoice == 0) break;

        int n = 0;
        vector<vector<long long>> dist;
        vector<vector<int>> nextNode;

        if (srcChoice == 1) {
            n = readInt("Введіть кількість вершин графу N (від 2 до 50): ", 2, 50);
            if (!readDistanceMatrix(n, dist, nextNode)) break;
        }
        else {
            loadPresetTest(srcChoice - 1, n, dist, nextNode);
            cout << "Завантажено Тест " << (srcChoice - 1) << " (кількість вершин: " << n << ").\n";
        }

        bool noNegCycle = floydWarshall(n, dist, nextNode);
        if (!noNegCycle) {
            cout << "\n[УВАГА] У графі виявлено цикл від'ємної ваги! Найкоротші шляхи не визначені коректно.\n";
            continue;
        }

        while (true) {
            cout << "\nОберіть режим роботи алгоритму:\n";
            cout << "  1 - Пошук найкоротших шляхів для ВСІХ пар вершин (матриці D та NEXT)\n";
            cout << "  2 - Пошук найкоротшого шляху для КОНКРЕТНОЇ пари вершин (u -> v)\n";
            cout << "  3 - Обрати іншу матрицю вхідних даних\n";
            cout << "  0 - Завершити роботу\n";

            int mode = readInt("Режим: ", 0, 3);
            if (mode == 0) return 0;
            if (mode == 3) break;

            if (mode == 1) {
                printAllPairsMatrices(n, dist, nextNode);
            }
            else if (mode == 2) {
                int u = readInt("Введіть початкову вершину u (1.." + to_string(n) + "): ", 1, n);
                int v = readInt("Введіть кінцеву вершину v (1.." + to_string(n) + "): ", 1, n);
                if (u == v) {
                    cout << "Початкова та кінцева вершини співпадають: шлях [" << u << "], відстань = 0.\n";
                }
                else if (dist[u - 1][v - 1] >= INF / 2) {
                    cout << "Шляху з вершини " << u << " у вершину " << v << " не існує (відстань = INF).\n";
                }
                else {
                    vector<int> path = getPath(u - 1, v - 1, nextNode);
                    cout << "Найкоротший шлях (" << u << " -> " << v << "): ";
                    for (size_t idx = 0; idx < path.size(); ++idx) {
                        cout << path[idx] << (idx + 1 < path.size() ? " -> " : "");
                    }
                    cout << "\nМінімальна відстань: " << dist[u - 1][v - 1] << "\n";
                }
            }
        }
    }

    return 0;
}