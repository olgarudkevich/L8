# Завдання 1

<img width="974" height="49" alt="image" src="https://github.com/user-attachments/assets/54c4b859-0572-45ba-aaf8-ae501168666e" />
 
## Алгоритм програми
Програма створює динамічний одновимірний масив цілих чисел за допомогою оператора new, заповнює його випадковими числами та виводить елементи у dataGridView1. Під час проходу по масиву підраховується кількість від'ємних елементів (arr[i] < 0), результат виводиться у вікні MessageBox, після чого виділена пам'ять звільняється оператором delete[].
## Код
```
private: System::Void MyForm_Load(System::Object^ sender, System::EventArgs^ e) {
    dataGridView1->ColumnCount = 1;
    dataGridView1->Columns[0]->Name = "Value";
}
private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
    // Гарантуємо, що у таблиці є хоча б один стовпець
    if (dataGridView1->ColumnCount == 0) {
        dataGridView1->ColumnCount = 1;
        dataGridView1->Columns[0]->Name = "Value";
    }

    int size = 10;                     // розмір динамічного масиву
    int* arr = new int[size];          // виділення динамічної пам'яті під масив
    int negCount = 0;                  // лічильник від'ємних елементів

    dataGridView1->Rows->Clear();
    listBox1->Items->Clear();          // якщо назва інша (наприклад listBox2), заміни тут

    for (int i = 0; i < size; i++) {
        arr[i] = rand() % 21 - 10;     // випадкові числа від -10 до 10
        dataGridView1->Rows->Add(arr[i].ToString());

        if (arr[i] < 0) {
            negCount++;
            listBox1->Items->Add(arr[i].ToString()); // додаємо від'ємне число у список
        }
    }

    if (negCount == 0) {
        listBox1->Items->Add("Від'ємних елементів немає");
    }

    String^ message = String::Format("Кількість від'ємних елементів у масиві: {0}", negCount);
    MessageBox::Show(message, "Результат");

    delete[] arr;
}
```
 <img width="974" height="557" alt="image" src="https://github.com/user-attachments/assets/9b36605d-8d04-4a13-b24a-3b5671a6f3f8" />

# Завдання 2

 <img width="974" height="58" alt="image" src="https://github.com/user-attachments/assets/c246414d-fac9-4e34-86fd-1a5a78393e68" />

## Алгоритм програми
Програма створює динамічний двовимірний масив цілих чисел (int**), заповнює його випадковими значеннями та виводить матрицю у dataGridView2. Під час перебору всіх елементів підраховується кількість від'ємних чисел (arr[i][j] < 0), знайдені від'ємні значення з їхніми позиціями виводяться у listBox2, загальна кількість — у MessageBox, а виділена пам'ять послідовно звільняється через delete[].
## Код
```
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
    int rows = 4;                      // кількість рядків двовимірного масиву
    int cols = 5;                      // кількість стовпців двовимірного масиву

    // Виділення пам'яті під динамічний двовимірний масив
    int** arr = new int*[rows];
    for (int i = 0; i < rows; i++) {
        arr[i] = new int[cols];
    }

    // Налаштування розміру таблиці та очищення списку
    dataGridView2->RowCount = rows;
    dataGridView2->ColumnCount = cols;
    listBox2->Items->Clear();

    int negCount = 0;                  // лічильник від'ємних елементів

    // Заповнення масиву, виведення у dataGridView2 та підрахунок від'ємних елементів
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            arr[i][j] = rand() % 21 - 10; // випадкові числа від -10 до 10
            dataGridView2->Rows[i]->Cells[j]->Value = arr[i][j].ToString();

            if (arr[i][j] < 0) {
                negCount++;
                String^ itemText = "[" + (i + 1).ToString() + "," + (j + 1).ToString() + "] = " + arr[i][j].ToString();
                listBox2->Items->Add(itemText);
            }
        }
    }

    if (negCount == 0) {
        listBox2->Items->Add("Від'ємних елементів немає");
    }

    String^ message = String::Format("Кількість від'ємних елементів у двовимірному масиві: {0}", negCount);
    MessageBox::Show(message, "Результат");

    // Звільнення динамічної пам'яті (спочатку кожен рядок, потім масив вказівників)
    for (int i = 0; i < rows; i++) {
        delete[] arr[i];
    }
    delete[] arr;
}
```
 <img width="974" height="591" alt="image" src="https://github.com/user-attachments/assets/5c8da52c-a3ef-4d08-8157-280cf501af08" />

