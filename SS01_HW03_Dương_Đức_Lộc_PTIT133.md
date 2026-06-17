prompt : hãy đọc đoạn code tính VAT trên và cho tôi biết rủi ro khi amount = 0 hoặc là số âm . Và sau đó hãy sửa đoạn code cho đúng

```java
public class TaxCalculator {

    // Thuế VAT 10%
    private static final double VAT_RATE = 0.1;

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount phải lớn hơn 0");
        }

        return amount * VAT_RATE;
    }

    public static void main(String[] args) {
        double amount = 1000;

        double vat = calculateVAT(amount);

        System.out.println("Amount: " + amount);
        System.out.println("VAT: " + vat);
    }
}
```