import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.sql.*;

public class CompetitionRegistrationForm extends JFrame implements ActionListener {

    private JTextField nameField, matricField, cgpaField;
    private JComboBox<String> departmentBox;
    private JRadioButton maleButton, femaleButton;
    private JButton registerButton, searchButton, resetButton;

    // Database Connection Info
    private static final String JDBC_DRIVER = "com.mysql.cj.jdbc.Driver";
    private static final String DB_URL = "jdbc:mysql://localhost:3306/student_db";
    private static final String DB_USER = "root";
    private static final String DB_PASSWORD = "";

    public CompetitionRegistrationForm() {
        setTitle("JAVA COMPETITION 2025");
        setSize(400, 350);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        // Title Panel
        JPanel titlePanel = new JPanel();
        JLabel titleLabel = new JLabel("Student Registration Form");
        titleLabel.setFont(new Font("Arial", Font.BOLD, 18));
        titlePanel.add(titleLabel);
        add(titlePanel, BorderLayout.NORTH);

        // Form Panel
        JPanel formPanel = new JPanel(new GridLayout(6, 2, 8, 8));

        formPanel.add(new JLabel("Name:"));
        nameField = new JTextField();
        formPanel.add(nameField);

        formPanel.add(new JLabel("Matric Number:"));
        matricField = new JTextField();
        formPanel.add(matricField);

        formPanel.add(new JLabel("Gender:"));
        JPanel genderPanel = new JPanel();
        maleButton = new JRadioButton("Male");
        femaleButton = new JRadioButton("Female");

        ButtonGroup genderGroup = new ButtonGroup();
        genderGroup.add(maleButton);
        genderGroup.add(femaleButton);

        genderPanel.add(maleButton);
        genderPanel.add(femaleButton);
        formPanel.add(genderPanel);

        formPanel.add(new JLabel("Department:"));
        String[] departments = {"Please Select", "JTMK", "JRKV"};
        departmentBox = new JComboBox<>(departments);
        formPanel.add(departmentBox);

        formPanel.add(new JLabel("CGPA:"));
        cgpaField = new JTextField();
        formPanel.add(cgpaField);

        add(formPanel, BorderLayout.CENTER);

        // Button Panel
        JPanel buttonPanel = new JPanel(new FlowLayout());
        registerButton = new JButton("Register");
        searchButton = new JButton("Search");
        resetButton = new JButton("Reset");

        registerButton.addActionListener(this);
        searchButton.addActionListener(this);
        resetButton.addActionListener(this);

        buttonPanel.add(registerButton);
        buttonPanel.add(searchButton);
        buttonPanel.add(resetButton);

        add(buttonPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == registerButton) {
            registerUser();
        } else if (e.getSource() == searchButton) {
            searchUser();
        } else if (e.getSource() == resetButton) {
            resetForm();
        }
    }

    private void registerUser() {
        String name = nameField.getText();
        String matric = matricField.getText();
        String gender = maleButton.isSelected() ? "Male" :
                        (femaleButton.isSelected() ? "Female" : "");
        String department = (String) departmentBox.getSelectedItem();
        String cgpa = cgpaField.getText();

        if (name.isEmpty() || matric.isEmpty() || gender.isEmpty() || cgpa.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Please fill all fields!", "Error",
                    JOptionPane.ERROR_MESSAGE);
            return;
        }

        try (Connection conn = DriverManager.getConnection(DB_URL, DB_USER, DB_PASSWORD);
             PreparedStatement stmt = conn.prepareStatement(
                     "INSERT INTO students (name, matric, gender, department, cgpa) VALUES (?, ?, ?, ?, ?)")) {

            stmt.setString(1, name);
            stmt.setString(2, matric);
            stmt.setString(3, gender);
            stmt.setString(4, department);
            stmt.setDouble(5, Double.parseDouble(cgpa));
            stmt.executeUpdate();

            JOptionPane.showMessageDialog(this, "Registration Successful!");

        } catch (SQLIntegrityConstraintViolationException ex) {
            JOptionPane.showMessageDialog(this, "Matric number already exists!",
                    "Error", JOptionPane.ERROR_MESSAGE);
        } catch (Exception ex) {
            ex.printStackTrace();
            JOptionPane.showMessageDialog(this, "Database Error!", "Error",
                    JOptionPane.ERROR_MESSAGE);
        }
    }

    private void searchUser() {
        String matric = JOptionPane.showInputDialog(this, "Enter Matric Number to Search:");

        if (matric != null) {
            try (Connection conn = DriverManager.getConnection(DB_URL, DB_USER, DB_PASSWORD);
                 PreparedStatement stmt = conn.prepareStatement(
                         "SELECT * FROM students WHERE matric = ?")) {

                stmt.setString(1, matric);
                ResultSet rs = stmt.executeQuery();

                if (rs.next()) {
                    String result =
                            "Name: " + rs.getString("name") +
                                    "\nMatric: " + rs.getString("matric") +
                                    "\nGender: " + rs.getString("gender") +
                                    "\nDepartment: " + rs.getString("department") +
                                    "\nCGPA: " + rs.getDouble("cgpa");

                    JOptionPane.showMessageDialog(this, result,
                            "Search Result", JOptionPane.INFORMATION_MESSAGE);

                } else {
                    JOptionPane.showMessageDialog(this, "Matric Number not found!",
                            "Error", JOptionPane.ERROR_MESSAGE);
                }

            } catch (Exception ex) {
                ex.printStackTrace();
                JOptionPane.showMessageDialog(this, "Database Error!",
                        "Error", JOptionPane.ERROR_MESSAGE);
            }
        }
    }

    private void resetForm() {
        nameField.setText("");
        matricField.setText("");
        maleButton.setSelected(false);
        femaleButton.setSelected(false);
        departmentBox.setSelectedIndex(0);
        cgpaField.setText("");
    }

    public static void main(String[] args) {
        new CompetitionRegistrationForm();
    }
}
