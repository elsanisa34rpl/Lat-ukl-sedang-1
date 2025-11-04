# Lat-ukl-sedang-1


Bagian 1 
      
         import java.util.Scanner;

       public class Faktorial {
        public static void main(String[] args) {
        Scanner input = new Scanner(System.in)
        System.out.print("Masukkan bilangan bulat positif: ");
        int n = input.nextInt();

Program ini digunakan untuk menghitung faktorial dari sebuah bilangan bulat positif.
Pertama, program meminta pengguna memasukkan sebuah angka, lalu menyimpannya ke dalam variabel n.
Nilai ini nantinya akan diproses untuk mencari hasil faktorial, yaitu hasil perkalian semua bilangan dari 1 sampai n
(contohnya, jika n = 5, maka faktorialnya adalah 5 × 4 × 3 × 2 × 1 = 120).

        if (n < 0) {
            System.out.println("Bilangan tidak boleh negatif!");
        } else {
            long faktorial = 1;

            for (int i = 1; i <= n; i++) {
                faktorial *= i;
            }
            System.out.println("Faktorial dari " + n + " adalah: " + faktorial);
        }
        input.close();
    }
    }


Program ini digunakan untuk **menghitung faktorial dari sebuah bilangan bulat yang dimasukkan pengguna**.
Dengan kata lain: pengguna mengetik angka, program mengecek apakah angka itu negatif atau tidak, kemudian
menghitung hasil perkalian semua bilangan dari 1 sampai angka tersebut dan menampilkannya.

screeanshot output

<img width="1462" height="858" alt="Screenshot 2025-11-05 001722" src="https://github.com/user-attachments/assets/b2744ee2-055a-4a7f-9102-e1bdf552dd22" />



