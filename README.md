# Upgraded-AI-Banking-System
A Java Swing-based Banking Management System with AI-powered financial assistant.


import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;
import java.util.List;

public class AnanthaBankAI extends JFrame {
    private final Bank bank = new Bank();

    public AnanthaBankAI() {
        setTitle("Anantha Bank (AI Enhanced)");
        setSize(500, 460);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(8, 1, 10, 10));
        setLocationRelativeTo(null);

        Font btnFont = new Font("SansSerif", Font.PLAIN, 16);
        Color btnColor = new Color(200, 220, 240);

        JButton addBtn = mkBtn("Add Customer", btnFont, btnColor);
        JButton delBtn = mkBtn("Delete Customer", btnFont, btnColor);
        JButton viewBtn = mkBtn("View Customers", btnFont, btnColor);
        JButton depositBtn = mkBtn("Deposit", btnFont, btnColor);
        JButton withdrawBtn = mkBtn("Withdraw", btnFont, btnColor);
        JButton statsBtn = mkBtn("View Statistics", btnFont, btnColor);
        JButton aiBtn = mkBtn("AI Assistant", btnFont, new Color(180, 220, 200));
        JButton exitBtn = mkBtn("Exit", btnFont, new Color(240, 200, 200));

        add(addBtn); add(delBtn); add(viewBtn); add(depositBtn);
        add(withdrawBtn); add(statsBtn); add(aiBtn); add(exitBtn);

        // --- Actions ---
        addBtn.addActionListener(e -> {
            String name = askText("Customer Name:");
            if (name == null) return;
            Integer acc = askInt("Account Number:");
            if (acc == null) return;
            Double bal = askDouble("Initial Balance:");
            if (bal == null) return;

            String msg = bank.addCustomer(name, acc, bal);
            info(msg);
        });

        delBtn.addActionListener(e -> {
            Integer acc = askInt("Enter Account Number to Delete:");
            if (acc == null) return;
            boolean removed = bank.deleteCustomer(acc);
            info(removed ? "🗑️ Customer deleted." : "⚠️ Customer not found.");
        });

        viewBtn.addActionListener(e -> showBig("Customer List", bank.formatCustomers()));

        depositBtn.addActionListener(e -> {
            Integer acc = askInt("Account Number:");
            if (acc == null) return;
            Double amt = askDouble("Deposit Amount:");
            if (amt == null) return;
            info(bank.deposit(acc, amt));
        });

        withdrawBtn.addActionListener(e -> {
            Integer acc = askInt("Account Number:");
            if (acc == null) return;
            Double amt = askDouble("Withdrawal Amount:");
            if (amt == null) return;
            info(bank.withdraw(acc, amt));
        });

        statsBtn.addActionListener(e -> showBig("Bank Statistics", bank.stats()));

        // ✅ AI Insights always shown in a scrollable dialog
        aiBtn.addActionListener(e -> showBig("AI Insights", bank.aiInsights()));

        exitBtn.addActionListener(e -> System.exit(0));
    }

    // --- Helpers (GUI) ---
    private static JButton mkBtn(String text, Font f, Color c) {
        JButton b = new JButton(text);
        b.setFont(f); b.setBackground(c); b.setFocusPainted(false);
        return b;
    }
    private static void info(String msg) {
        JOptionPane.showMessageDialog(null, msg, "Info", JOptionPane.INFORMATION_MESSAGE);
    }
    private static void showBig(String title, String text) {
        JTextArea ta = new JTextArea(text, 12, 40);
        ta.setEditable(false);
        ta.setFont(new Font("Monospaced", Font.PLAIN, 13));
        JScrollPane sp = new JScrollPane(ta);
        sp.setPreferredSize(new Dimension(440, 240));
        JOptionPane.showMessageDialog(null, sp, title, JOptionPane.INFORMATION_MESSAGE);
    }
    private static String askText(String prompt) {
        return JOptionPane.showInputDialog(null, prompt, "Input", JOptionPane.QUESTION_MESSAGE);
    }
    private static Integer askInt(String prompt) {
        while (true) {
            String s = askText(prompt);
            if (s == null) return null;
            try { return Integer.parseInt(s.trim()); }
            catch (NumberFormatException e) { info("Please enter a valid integer."); }
        }
    }
    private static Double askDouble(String prompt) {
        while (true) {
            String s = askText(prompt);
            if (s == null) return null;
            try { return Double.parseDouble(s.trim()); }
            catch (NumberFormatException e) { info("Please enter a valid number."); }
        }
    }

    // --- Model + Logic (inner static classes so no classpath conflicts) ---
    static class Customer {
        String name; int accountNumber; double balance;
        Customer(String n, int a, double b){ name=n; accountNumber=a; balance=b; }
        public String toString(){ return String.format("%-12s | Acc: %-8d | Bal: %.2f", name, accountNumber, balance); }
    }

    static class Bank {
        private final List<Customer> customers = new ArrayList<>();
        private int completed = 0, pending = 0;

        String addCustomer(String name, int acc, double bal){
            // prevent duplicate account numbers
            for (Customer c : customers) if (c.accountNumber == acc) return "⚠️ Account already exists.";
            customers.add(new Customer(name, acc, bal));
            return "✅ Customer added.";
        }
        boolean deleteCustomer(int acc){
            return customers.removeIf(c -> c.accountNumber == acc);
        }
        String formatCustomers(){
            if (customers.isEmpty()) return "No customers available.";
            StringBuilder sb = new StringBuilder();
            for (Customer c : customers) sb.append(c).append('\n');
            return sb.toString();
        }
        String deposit(int acc, double amt){
            for (Customer c : customers){
                if (c.accountNumber == acc){
                    c.balance += amt;
                    completed++;
                    return String.format("💰 Deposit successful. New balance: %.2f", c.balance);
                }
            }
            pending++;
            return "⚠️ Account not found.";
        }
        String withdraw(int acc, double amt){
            for (Customer c : customers){
                if (c.accountNumber == acc){
                    if (amt > c.balance) return "❌ Insufficient balance.";
                    if (amt > 0.80 * c.balance) {
                        // fraud/risk hint included in message
                        c.balance -= amt; completed++;
                        return String.format("⚠️ Large withdrawal detected.\nWithdrawal successful. New balance: %.2f", c.balance);
                    }
                    c.balance -= amt; completed++;
                    return String.format("💸 Withdrawal successful. New balance: %.2f", c.balance);
                }
            }
            pending++;
            return "⚠️ Account not found.";
        }
        String stats(){
            return "📊 Bank Statistics\n" +
                   "Total Customers: " + customers.size() + "\n" +
                   "Completed Transactions: " + completed + "\n" +
                   "Pending Transactions: " + pending;
        }
        String aiInsights(){
            if (customers.isEmpty()) return "⚠️ No data available for insights.";
            double total = 0;
            Customer min = customers.get(0), max = customers.get(0);
            for (Customer c : customers){
                total += c.balance;
                if (c.balance < min.balance) min = c;
                if (c.balance > max.balance) max = c;
            }
            double avg = total / customers.size();
            return String.format(
                "🤖 AI Insights\nAverage Balance: %.2f\nLowest Balance: %s (%.2f)\nHighest Balance: %s (%.2f)\nRecommendation: %s",
                avg, min.name, min.balance, max.name, max.balance,
                (min.balance < 500 ? "⚠️ Advise " + min.name + " to deposit more." : "✅ All accounts look healthy.")
            );
        }
    }

    public static void main(String[] args) {
        // simple login
        String user = askText("Enter Username:");
        String pass = askText("Enter Password:");
        if (!"Anantha".equals(user) || !"happy".equals(pass)) {
            JOptionPane.showMessageDialog(null, "Invalid login!", "Error", JOptionPane.ERROR_MESSAGE);
            System.exit(0);
        }
        SwingUtilities.invokeLater(() -> new AnanthaBankAI().setVisible(true));
    }
}
