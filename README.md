# warehouse-stock-managenment

import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.awt.event.*;
import java.io.*;
import java.util.ArrayList;

// Custom Exception
class DuplicateProductException extends Exception {
    DuplicateProductException(String message) {
        super(message);
    }
}

// Custom Exception
class InsufficientStockException extends Exception {
    InsufficientStockException(String message) {
        super(message);
    }
}

// Parent Class
class Product implements Serializable {

    private static final long serialVersionUID = 1L;

    private int productId;
    private String productName;
    private String category;
    private int quantity;
    private double price;

    Product(int id, String name, String category,
            int quantity, double price) {

        this.productId = id;
        this.productName = name;
        this.category = category;
        this.quantity = quantity;
        this.price = price;
    }

    public int getProductId() {
        return productId;
    }

    public String getProductName() {
        return productName;
    }

    public String getCategory() {
        return category;
    }

    public int getQuantity() {
        return quantity;
    }

    public double getPrice() {
        return price;
    }

    public void setQuantity(int quantity) {
        this.quantity = quantity;
    }

    public double getTotalValue() {
        return quantity * price;
    }
}

// Child Class
class StockProduct extends Product {

    StockProduct(int id, String name, String category,
                 int quantity, double price) {

        super(id, name, category, quantity, price);
    }
}

// Interface
interface StockOperations {

    void addProduct(Product p)
            throws DuplicateProductException;

    void removeProduct(int id);

    Product searchProduct(int id);

    void updateStock(int id, int quantity, boolean increase)
            throws InsufficientStockException;
}

// Warehouse Class
class Warehouse implements StockOperations {

    private ArrayList<Product> products;

    Warehouse() {
        products = loadProducts();
    }

    public void addProduct(Product p)
            throws DuplicateProductException {

        if (searchProduct(p.getProductId()) != null) {
            throw new DuplicateProductException(
                    "Product ID already exists!");
        }

        products.add(p);
        saveProducts();
    }

    public void removeProduct(int id) {

        Product p = searchProduct(id);

        if (p != null) {
            products.remove(p);
            saveProducts();
        }
    }

    public Product searchProduct(int id) {

        for (Product p : products) {

            if (p.getProductId() == id) {
                return p;
            }
        }

        return null;
    }

    public void updateStock(int id, int amount, boolean increase)
            throws InsufficientStockException {

        Product p = searchProduct(id);

        if (p == null) {
            return;
        }

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Quantity must be positive!");
        }

        if (increase) {

            p.setQuantity(p.getQuantity() + amount);

        } else {

            if (amount > p.getQuantity()) {
                throw new InsufficientStockException(
                        "Insufficient stock available!");
            }

            p.setQuantity(p.getQuantity() - amount);
        }

        saveProducts();
    }

    public ArrayList<Product> getProducts() {
        return products;
    }

    public double getTotalValue() {

        double total = 0;

        for (Product p : products) {
            total += p.getTotalValue();
        }

        return total;
    }

    public int getTotalUnits() {

        int total = 0;

        for (Product p : products) {
            total += p.getQuantity();
        }

        return total;
    }

    public int getLowStockCount() {

        int count = 0;

        for (Product p : products) {

            if (p.getQuantity() < 10) {
                count++;
            }
        }

        return count;
    }

    // Save records using Serialization
    public void saveProducts() {

        try (ObjectOutputStream out =
                     new ObjectOutputStream(
                             new FileOutputStream("warehouse.dat"))) {

            out.writeObject(products);

        } catch (IOException e) {

            JOptionPane.showMessageDialog(
                    null, "Error saving records: " + e.getMessage());
        }
    }

    // Load records using Deserialization
    @SuppressWarnings("unchecked")
    private ArrayList<Product> loadProducts() {

        File file = new File("warehouse.dat");

        if (!file.exists()) {
            return new ArrayList<Product>();
        }

        try (ObjectInputStream in =
                     new ObjectInputStream(
                             new FileInputStream(file))) {

            return (ArrayList<Product>) in.readObject();

        } catch (Exception e) {

            JOptionPane.showMessageDialog(
                    null, "Unable to load previous records.");

            return new ArrayList<Product>();
        }
    }
}

// Main GUI Class
public class Main extends JFrame implements ActionListener {

    Warehouse warehouse;

    JTextField idField, nameField, categoryField;
    JTextField quantityField, priceField;

    JTable table;
    DefaultTableModel model;

    JLabel totalProductsLabel;
    JLabel totalUnitsLabel;
    JLabel lowStockLabel;
    JLabel totalValueLabel;

    JButton addButton, clearButton;
    JButton searchButton, updateButton;
    JButton removeButton, lowStockButton;
    JButton summaryButton, refreshButton;

    Main() {

        warehouse = new Warehouse();

        setTitle("Warehouse Stock Monitoring System");

        setSize(1100, 700);

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        setLocationRelativeTo(null);

        setLayout(new BorderLayout(10, 10));

        // Header
        JLabel heading = new JLabel(
                "WAREHOUSE STOCK MONITORING SYSTEM",
                SwingConstants.CENTER);

        heading.setFont(new Font("Arial", Font.BOLD, 25));

        heading.setForeground(Color.WHITE);

        heading.setOpaque(true);

        heading.setBackground(new Color(31, 78, 121));

        heading.setBorder(BorderFactory.createEmptyBorder(20, 10, 20, 10));

        add(heading, BorderLayout.NORTH);

        // Main Center Panel
        JPanel centerPanel = new JPanel(new BorderLayout(10, 10));

        centerPanel.setBorder(
                BorderFactory.createEmptyBorder(10, 15, 10, 15));

        // Dashboard
        JPanel dashboard = new JPanel(new GridLayout(1, 4, 10, 10));

        totalProductsLabel = new JLabel("", SwingConstants.CENTER);
        totalUnitsLabel = new JLabel("", SwingConstants.CENTER);
        lowStockLabel = new JLabel("", SwingConstants.CENTER);
        totalValueLabel = new JLabel("", SwingConstants.CENTER);

        dashboard.add(createCard("TOTAL PRODUCTS", totalProductsLabel));
        dashboard.add(createCard("TOTAL UNITS", totalUnitsLabel));
        dashboard.add(createCard("LOW STOCK", lowStockLabel));
        dashboard.add(createCard("STOCK VALUE", totalValueLabel));

        centerPanel.add(dashboard, BorderLayout.NORTH);

        // Product Table
        String[] columns = {
                "Product ID", "Product Name", "Category",
                "Quantity", "Price", "Total Value"
        };

        model = new DefaultTableModel(columns, 0) {

            public boolean isCellEditable(int row, int column) {
                return false;
            }
        };

        table = new JTable(model);

        table.setRowHeight(28);

        table.setFont(new Font("Arial", Font.PLAIN, 13));

        table.getTableHeader().setFont(
                new Font("Arial", Font.BOLD, 13));

        JScrollPane scrollPane = new JScrollPane(table);

        centerPanel.add(scrollPane, BorderLayout.CENTER);

        add(centerPanel, BorderLayout.CENTER);

        // Bottom Panel
        JPanel bottomPanel = new JPanel(new BorderLayout(10, 10));

        // Input Form
        JPanel formPanel = new JPanel(new GridLayout(2, 5, 8, 8));

        formPanel.setBorder(BorderFactory.createTitledBorder(
                "Product Information"));

        idField = new JTextField();
        nameField = new JTextField();
        categoryField = new JTextField();
        quantityField = new JTextField();
        priceField = new JTextField();

        formPanel.add(createInput("Product ID", idField));
        formPanel.add(createInput("Product Name", nameField));
        formPanel.add(createInput("Category", categoryField));
        formPanel.add(createInput("Quantity", quantityField));
        formPanel.add(createInput("Price", priceField));

        addButton = new JButton("Add Product");
        clearButton = new JButton("Clear Fields");
        searchButton = new JButton("Search");
        updateButton = new JButton("Update Stock");
        removeButton = new JButton("Remove");
        lowStockButton = new JButton("Low Stock");
        summaryButton = new JButton("Summary");
        refreshButton = new JButton("Refresh");

        JButton[] buttons = {
                addButton, clearButton, searchButton, updateButton,
                removeButton, lowStockButton, summaryButton, refreshButton
        };

        JPanel buttonPanel = new JPanel(new GridLayout(2, 4, 8, 8));

        for (JButton button : buttons) {

            button.setFont(new Font("Arial", Font.BOLD, 12));

            button.addActionListener(this);

            buttonPanel.add(button);
        }

        bottomPanel.add(formPanel, BorderLayout.NORTH);
        bottomPanel.add(buttonPanel, BorderLayout.CENTER);

        add(bottomPanel, BorderLayout.SOUTH);

        refreshTable();

        setVisible(true);
    }

    // Create Dashboard Card
    JPanel createCard(String title, JLabel valueLabel) {

        JPanel panel = new JPanel(new BorderLayout(5, 10));

        panel.setBackground(new Color(225, 238, 250));

        panel.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(
                        new Color(31, 78, 121)),
                BorderFactory.createEmptyBorder(12, 5, 12, 5)));

        JLabel titleLabel = new JLabel(title, SwingConstants.CENTER);

        titleLabel.setFont(new Font("Arial", Font.BOLD, 12));

        valueLabel.setFont(new Font("Arial", Font.BOLD, 17));

        panel.add(titleLabel, BorderLayout.NORTH);

        panel.add(valueLabel, BorderLayout.CENTER);

        return panel;
    }

    // Create Input Fields
    JPanel createInput(String label, JTextField field) {

        JPanel panel = new JPanel(new BorderLayout(3, 3));

        panel.add(new JLabel(label), BorderLayout.NORTH);

        panel.add(field, BorderLayout.CENTER);

        return panel;
    }

    // Refresh Table
    void refreshTable() {

        model.setRowCount(0);

        for (Product p : warehouse.getProducts()) {

            model.addRow(new Object[] {
                    p.getProductId(),
                    p.getProductName(),
                    p.getCategory(),
                    p.getQuantity(),
                    p.getPrice(),
                    p.getTotalValue()
            });
        }

        updateDashboard();
    }

    // Update Dashboard
    void updateDashboard() {

        totalProductsLabel.setText(
                String.valueOf(warehouse.getProducts().size()));

        totalUnitsLabel.setText(
                String.valueOf(warehouse.getTotalUnits()));

        lowStockLabel.setText(
                String.valueOf(warehouse.getLowStockCount()));

        totalValueLabel.setText(
                String.format("Rs. %.2f", warehouse.getTotalValue()));
    }

    // Clear Input Fields
    void clearFields() {

        idField.setText("");
        nameField.setText("");
        categoryField.setText("");
        quantityField.setText("");
        priceField.setText("");
    }

    // Get Product ID
    int getProductId() {

        return Integer.parseInt(idField.getText().trim());
    }

    // Button Events
    public void actionPerformed(ActionEvent e) {

        try {

            // Add Product
            if (e.getSource() == addButton) {

                int id = getProductId();

                String name = nameField.getText().trim();

                String category = categoryField.getText().trim();

                int quantity = Integer.parseInt(
                        quantityField.getText().trim());

                double price = Double.parseDouble(
                        priceField.getText().trim());

                if (id <= 0 || quantity < 0 || price < 0
                        || name.isEmpty() || category.isEmpty()) {

                    throw new IllegalArgumentException(
                            "Please enter valid product details!");
                }

                Product p = new StockProduct(
                        id, name, category, quantity, price);

                warehouse.addProduct(p);

                refreshTable();

                clearFields();

                JOptionPane.showMessageDialog(
                        this, "Product added successfully!");

            }

            // Clear Fields
            else if (e.getSource() == clearButton) {

                clearFields();
            }

            // Search Product
            else if (e.getSource() == searchButton) {

                int id = getProductId();

                Product p = warehouse.searchProduct(id);

                if (p == null) {

                    JOptionPane.showMessageDialog(
                            this, "Product not found!");

                } else {

                    JOptionPane.showMessageDialog(
                            this,
                            "Product ID: " + p.getProductId()
                            + "\nName: " + p.getProductName()
                            + "\nCategory: " + p.getCategory()
                            + "\nQuantity: " + p.getQuantity()
                            + "\nPrice: " + p.getPrice()
                            + "\nTotal Value: " + p.getTotalValue(),
                            "Product Details",
                            JOptionPane.INFORMATION_MESSAGE);
                }
            }

            // Update Stock
            else if (e.getSource() == updateButton) {

                int id = getProductId();

                Product p = warehouse.searchProduct(id);

                if (p == null) {

                    JOptionPane.showMessageDialog(
                            this, "Product not found!");

                } else {

                    String[] options = {
                            "Increase Stock", "Decrease Stock"
                    };

                    int operation = JOptionPane.showOptionDialog(
                            this,
                            "Choose stock operation",
                            "Update Stock",
                            JOptionPane.DEFAULT_OPTION,
                            JOptionPane.QUESTION_MESSAGE,
                            null, options, options[0]);

                    if (operation == -1) {
                        return;
                    }

                    String input = JOptionPane.showInputDialog(
                            this, "Enter quantity:");

                    if (input == null) {
                        return;
                    }

                    int amount = Integer.parseInt(input.trim());

                    warehouse.updateStock(
                            id, amount, operation == 0);

                    refreshTable();

                    JOptionPane.showMessageDialog(
                            this, "Stock updated successfully!");
                }
            }

            // Remove Product
            else if (e.getSource() == removeButton) {

                int id = getProductId();

                Product p = warehouse.searchProduct(id);

                if (p == null) {

                    JOptionPane.showMessageDialog(
                            this, "Product not found!");

                } else {

                    int confirm = JOptionPane.showConfirmDialog(
                            this,
                            "Are you sure you want to remove this product?",
                            "Confirm Removal",
                            JOptionPane.YES_NO_OPTION);

                    if (confirm == JOptionPane.YES_OPTION) {

                        warehouse.removeProduct(id);

                        refreshTable();

                        clearFields();

                        JOptionPane.showMessageDialog(
                                this, "Product removed successfully!");
                    }
                }
            }

            // Low Stock
            else if (e.getSource() == lowStockButton) {

                StringBuilder result = new StringBuilder();

                for (Product p : warehouse.getProducts()) {

                    if (p.getQuantity() < 10) {

                        result.append(p.getProductName())
                                .append(" - ")
                                .append(p.getQuantity())
                                .append(" units\n");
                    }
                }

                if (result.length() == 0) {

                    result.append("No low stock products.");

                }

                JOptionPane.showMessageDialog(
                        this, result.toString(),
                        "Low Stock Alert",
                        JOptionPane.WARNING_MESSAGE);
            }

            // Summary
            else if (e.getSource() == summaryButton) {

                JOptionPane.showMessageDialog(
                        this,
                        "Total Products: "
                        + warehouse.getProducts().size()
                        + "\nTotal Units: "
                        + warehouse.getTotalUnits()
                        + "\nLow Stock Products: "
                        + warehouse.getLowStockCount()
                        + "\nTotal Stock Value: Rs. "
                        + String.format("%.2f",
                        warehouse.getTotalValue()),
                        "Warehouse Summary",
                        JOptionPane.INFORMATION_MESSAGE);
            }

            // Refresh
            else if (e.getSource() == refreshButton) {

                refreshTable();

                JOptionPane.showMessageDialog(
                        this, "Inventory refreshed!");
            }

        } catch (DuplicateProductException |
                 InsufficientStockException ex) {

            JOptionPane.showMessageDialog(
                    this, ex.getMessage(),
                    "Error", JOptionPane.ERROR_MESSAGE);

        } catch (NumberFormatException ex) {

            JOptionPane.showMessageDialog(
                    this, "Please enter valid numeric values!",
                    "Input Error", JOptionPane.ERROR_MESSAGE);

        } catch (IllegalArgumentException ex) {

            JOptionPane.showMessageDialog(
                    this, ex.getMessage(),
                    "Input Error", JOptionPane.ERROR_MESSAGE);
        }
    }

    // Main Method
    public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> new Main());
    }
}
