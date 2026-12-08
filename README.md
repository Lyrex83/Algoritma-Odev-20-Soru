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
        double b = input.nextDouble

        double hipo = Math.sqrt(a*a + b*b);

        System.out.println("Hipotenüs" + hipo);
    }
}
```

### 3) Klavyeden girilen iki sayının toplamını, farkını, çarpımını ve bölümünü hesaplayan program.

```java
import java.util.Scanner;

public class Soru3 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("1. sayıyı giriniz: ");
        double s1 = input.nextDouble();

        System.out.print("2. sayıyı giriniz: ");
        double s2 = input.nextDouble();

        System.out.println("Toplam: " + (s1 + s2));
        System.out.println("Fark: " + (s1 - s2));
        System.out.println("Çarpım: " + (s1 * s2));

        if (s2 != 0) {
            System.out.println("Bölüm: " + (s1 / s2));
        } else {
            System.out.println("Bölüm: Tanımsız (0'a bölünemez)");
        }

        input.close();
    }
}
```
