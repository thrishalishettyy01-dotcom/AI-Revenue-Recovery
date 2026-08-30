# AI-Revenue-Recovery
import java.util.*;

public class RevenueRecovery {

    static class Invoice {
        String customer;
        double amount;
        int daysOverdue;
        int previousLatePayments;
        int remindersSent;

        Invoice(String customer, double amount, int daysOverdue,
                int previousLatePayments, int remindersSent) {

            this.customer = customer;
            this.amount = amount;
            this.daysOverdue = daysOverdue;
            this.previousLatePayments = previousLatePayments;
            this.remindersSent = remindersSent;
        }
    }

    static double calculateRisk(Invoice invoice) {

        double risk = 0;

        if (invoice.daysOverdue > 30)
            risk += 40;
        else if (invoice.daysOverdue > 15)
            risk += 25;
        else if (invoice.daysOverdue > 7)
            risk += 15;

        risk += invoice.previousLatePayments * 10;

        if (invoice.remindersSent >= 3)
            risk += 15;
        else if (invoice.remindersSent >= 1)
            risk += 5;

        if (invoice.amount > 100000)
            risk += 10;
        else if (invoice.amount > 50000)
            risk += 5;

        return Math.min(risk, 100);
    }

    static String getPriority(double risk) {

        if (risk >= 70)
            return "HIGH";
        else if (risk >= 40)
            return "MEDIUM";
        else
            return "LOW";
    }

    static String getAction(String priority) {

        switch (priority) {

            case "HIGH":
                return "Immediate call + payment link";

            case "MEDIUM":
                return "Send personalized reminder";

            default:
                return "Send normal payment reminder";
        }
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        ArrayList<Invoice> invoices = new ArrayList<>();

        System.out.print("Enter number of invoices: ");
        int n = sc.nextInt();

        for (int i = 0; i < n; i++) {

            System.out.println("\nInvoice " + (i + 1));

            System.out.print("Customer name: ");
            String customer = sc.next();

            System.out.print("Invoice amount: ");
            double amount = sc.nextDouble();

            System.out.print("Days overdue: ");
            int daysOverdue = sc.nextInt();

            System.out.print("Previous late payments: ");
            int previousLatePayments = sc.nextInt();

            System.out.print("Reminders already sent: ");
            int remindersSent = sc.nextInt();

            invoices.add(new Invoice(
                    customer,
                    amount,
                    daysOverdue,
                    previousLatePayments,
                    remindersSent
            ));
        }

        System.out.println("\n========== AI REVENUE RECOVERY ==========");

        double totalRiskAmount = 0;

        for (Invoice invoice : invoices) {

            double risk = calculateRisk(invoice);

            String priority = getPriority(risk);

            String action = getAction(priority);

            if (priority.equals("HIGH") ||
                    priority.equals("MEDIUM")) {

                totalRiskAmount += invoice.amount;
            }

            System.out.println("\nCustomer: " + invoice.customer);
            System.out.println("Invoice Amount: ₹" + invoice.amount);
            System.out.println("Days Overdue: " + invoice.daysOverdue);
            System.out.println("Risk Score: " + risk + "%");
            System.out.println("Priority: " + priority);
            System.out.println("Recommended Action: " + action);
        }

        System.out.println("\n==========================================");
        System.out.println("Potential Revenue At Risk: ₹" + totalRiskAmount);
        System.out.println("==========================================");

        sc.close();
    }
}