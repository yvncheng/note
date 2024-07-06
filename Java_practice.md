# Java 觀念練習題

- 如移除 main() 方法中 static 修飾字 產生哪一個結果？
> 可以編譯成功，但於執行時期會發生錯誤
> `Error: Could not find or load main class`

- About scanner
>```java
>public static void main(String[] args) {
>		Scanner sc = new Scanner("1 Platinum 2 Gold 3 Silver 4 Bronze");
>		Object data1 = sc.next();
>		Object data2 = sc.next();
>		Object data3 = sc.nextInt();
>		Object data4 = sc.nextLine();
>		sc.close();
>		System.out.println(data1.toString()); // 1
>		System.out.println(data2.toString()); // Platinum
>		System.out.println(data3.toString()); // 2
>		System.out.println(data4.toString()); // Gold 3 Silver 4 Bronze
>	}

> Scanner 類別不可用來讀檔案中二進位編碼的 byte 資料

- About variable
> ```java
>   public class Q18_Vehicle {
> 	public static double maxSpeed = 120;
> 	private double speed;
> 	
> 	public void accelerate() {
> 		speed += 5;
> 		System.out.println("Current speed: " + this.speed);
>   //		System.out.println("Current speed: " + Q18_Vehicle.speed); // Cannot make a static reference to the non-static field Q18_Vehicle.speed
>   //		System.out.println("Current speed: " + this.Q18_Vehicle.speed); // 無此用法
> 		
>   //		System.out.println("Max speed: " + static.maxSpeed); // 無此用法
>   	  	System.out.println("Max speed: " + Q18_Vehicle.maxSpeed);
>   //		System.out.println("Max speed: " + this.Q18_Vehicle.maxSpeed); // 無此用法
> 	}
> }

- 
