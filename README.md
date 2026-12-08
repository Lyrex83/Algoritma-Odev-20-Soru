# Algoritma-Odev-20-Soru
### 1) Klavyeden iki kenarı ve derece cinsinden aradaki açısı girilen üçgenin alanını hesaplayan program.

```java
import java.util.Scanner;

public class Soru1 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("1. kenarı giriniz: ");
        double a = input.nextDouble();

        System.out.print("2. kenarı giriniz: ");
        double b = input.nextDouble();

        System.out.print("Aradaki açıyı (derece) giriniz: ");
        double aci = input.nextDouble();

        double alan = 0.5 * a * b * Math.sin(Math.toRadians(aci));

        System.out.println("Üçgenin alanı: " + alan);
        
    }
}
```

### 2) Klavyeden iki dik kenarı girilen dik üçgenin hipotenüsünü hesaplayan program


```java
import java.util.Scanner;

public class Soru2 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.println("Kenar 1 Giriniz ");
        double a = input.nextDouble();

        System.out.println("Kenar 2 Giriniz");
        double b = input.nextDouble()

        double hipo = Math.sqrt(a*a + b*b);

        System.out.println("Hipotenüs" + hipo);
    }
}
```

### 3) Klavyeden girilen iki sayının toplamını ve çarpımını  hesaplayan program.

```java
import java.util.Scanner;

public class Soru3 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in); 
        
        System.out.println("Sayi 1 Giriniz");
        double a = input.nextDouble();

        System.out.println("Sayi 2 Giriniz");
        double b = input.nextDouble();

        System.out.println("Toplam: " + (a + b));
        System.out.println("Çarpim: " + (a * b));
    
    }
}
```
### 4) Klavyeden kütlesi ve molekül ağırlığı girilen maddenin mol sayısını hesaplayan program.
```java
import java.util.Scanner;

public class Soru4 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        
        System.out.println("Molekül ağirliğini giriniz");
        double Ma = input.nextDouble();
        
        System.out.println("Kütleyi giriniz");
        double M = input.nextDouble();
        
        double mol = M/Ma;
     

        System.out.println("Mol :" + mol);
         
     }
}
```
### 5) Klavyeden girilen sayı eğer 100'den büyükse o sayının %10'u kadar üstüne ilave eden program.
```java
import java.util.Scanner;

public class Soru5 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Bir sayi giriniz: ");
        double sayi = input.nextDouble();

        if(sayi >= 100){

            System.out.println("Sayi :" + (sayi + sayi/10));
         } else {
            System.out.println("Sayi" + sayi);
         }
   }
}
```
### 6) Klavyeden girilen iki sayıdan büyük olanı bulan program
```java
import java.util.Scanner;

public class Soru6 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("1. sayiyi giriniz: ");
        double sayi1 = input.nextDouble();

        System.out.print("2. sayiyi giriniz: ");
        double sayi2 = input.nextDouble();

        if (sayi1 > sayi2) {
            System.out.println("Büyük Sayi: " + sayi1);
        } else if (sayi2 > sayi1) {
            System.out.println("Büyük Sayi: " + sayi2);
        } else {
            System.out.println("İki sayi birbirine eşittir");
        }

    }
}
```
### 7)Klavyeden girilen a sayısının, yine klavyeden girilen b sayısına tam bölünüp bölünmediğini veren program.
```java
import java.util.Scanner;

public class Soru7 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        
        System.out.println("a'yı giriniz: ");
        double a = input.nextDouble();

        System.out.println("b 'yi giriniz: ");
        double b = input.nextDouble();

        if(a % b == 0){
        System.out.println("a sayisi b sayisina tam bölünür);
        } else {
        System.out.println("a sayisi b sayisina tam bölünmez");
        }
        
       }
  }
```

### 8) Klavyeden girilen pozitif bir a tamsayısının tam bölenlerini hesaplayıp listeleyen program.
```java
import java.util.Scanner;

public class Soru8 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        
        System.out.println("a'yı giriniz: ");
        double a = input.nextDouble();

        for(int i = 1 ; i <= a; i++){
        if (a % i == 0) {
        System.out.println(i);
        }
     }
  }
}
```
### 9) Klavyeden girilen pozitif bir sayının, tamsayı olup olmadığını test eden program.
```java
import java.util.Scanner;

public class Soru9 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Pozitif bir sayı giriniz: ");
        double sayi = input.nextDouble();

        if (sayi <= 0) {
            System.out.println("Lütfen pozitif  bir sayı giriniz.");
        } else if (sayi % 1 == 0) {
            System.out.println("Girilen sayı bir tamsayıdır.");
        } else {
            System.out.println("Girilen sayı tamsayı değildir.");
        }

        
    }
}
```
### 10) Kendi hanelerine tam bölünen 11-99 arasındaki tamsayıları listeleyen program.
```java
public class Soru10 {
    public static void main(String[] args) {
        System.out.println("11-99 arası kendi basamaklarına tam bölünen sayılar:");

        for (int sayi = 11; sayi <= 99; sayi++) {
            int onlar = sayi / 10;
            int birler = sayi % 10;

            if (onlar != 0 && birler != 0) {
                if (sayi % onlar == 0 && sayi % birler == 0) {
                    System.out.println(sayi);
                }
            }
        }
    }
}
    

