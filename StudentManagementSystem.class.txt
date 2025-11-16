import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.sql.*;

public class StudentManagementSystem extends JFrame implements ActionListener {

    // GUI Components
    JTextField txtId, txtName, txtAge, txtCourse;    // Text fields for user input
    @SuppressWarnings("rawtypes")
    JComboBox cmbGender;                             // Gender combo box
    JButton btnInsert, btnDisplay, btnReset;         // Buttons for actions
    JTextArea txtArea;                               // Display area for records

    // Database
    Connection conn;                                 // Database connection object

    public StudentManagementSystem() {
        setTitle("STUDENT MANAGEMENT SYSTEM");        // Window title
        setSize(600, 500);                            // Window size
        setDefaultCloseOperation(DO_NOTHING_ON_CLOSE); // Disable default closing
        setLocationRelativeTo(null);                  // Center the window

        // Add window listener for exit confirmation dialog
        addWindowListener(new WindowAdapter() {
            public void windowClosing(WindowEvent e) {
                exitConfirmation();
            }
        });

        connectDB();      // Connect to MySQL DB
        createGUI();      // Build the GUI layout
        setVisible(true); // Show window
    }

    void connectDB() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver"); // Load JDBC driver
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/school", "root", ""); // DB connection
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Database Error: " + e.getMessage());
        }
    }

    void createGUI() {
        // Main panel with padding
        JPanel main = new JPanel(new BorderLayout(10, 10));
        main.setBorder(BorderFactory.createEmptyBorder(15, 15, 15, 15));

        // Title label
        JLabel title = new JLabel("STUDENT MANAGEMENT SYSTEM", JLabel.CENTER);
        title.setFont(new Font("Arial", Font.BOLD, 20)); // Set font style

        // Panel for input fields
        JPanel form = new JPanel(new GridLayout(5, 2, 10, 10));
        form.setBorder(BorderFactory.createTitledBorder("Student Information"));

        // Student ID
        form.add(new JLabel("Student ID:"));
        txtId = new JTextField();                     // Input for ID
        form.add(txtId);

        // Name
        form.add(new JLabel("Name:"));
        txtName = new JTextField();                   // Input for name
        form.add(txtName);

        // Age
        form.add(new JLabel("Age:"));
        txtAge = new JTextField();                    // Input for age
        form.add(txtAge);

        // Course
        form.add(new JLabel("Course:"));
        txtCourse = new JTextField();                 // Input for course
        form.add(txtCourse);

        // Gender ComboBox
        form.add(new JLabel("Gender:"));
        String[] genders = {"Select Gender", "Male", "Female"}; // List options
        @SuppressWarnings("unchecked")
        JComboBox combo = new JComboBox(genders);
        cmbGender = combo;                            // Assign combo box
        form.add(cmbGender);

        // Buttons panel
        JPanel btnPanel = new JPanel(new FlowLayout());
        btnInsert = new JButton("INSERT");            // Insert button
        btnDisplay = new JButton("DISPLAY");          // Display button
        btnReset = new JButton("RESET");              // Reset button

        // Link action listeners
        btnInsert.addActionListener(this);
        btnDisplay.addActionListener(this);
        btnReset.addActionListener(this);

        // Add buttons to panel
        btnPanel.add(btnInsert);
        btnPanel.add(btnDisplay);
        btnPanel.add(btnReset);

        // Text area for displaying student records
        txtArea = new JTextArea(10, 50);
        txtArea.setEditable(false);                   // Prevent typing inside
        txtArea.setFont(new Font("Courier New", Font.PLAIN, 12));
        JScrollPane scroll = new JScrollPane(txtArea);
        scroll.setBorder(BorderFactory.createTitledBorder("Student Records"));

        // Add components into main layout
        main.add(title, BorderLayout.NORTH);
        main.add(form, BorderLayout.CENTER);

        JPanel bottom = new JPanel(new BorderLayout());
        bottom.add(btnPanel, BorderLayout.NORTH);
        bottom.add(scroll, BorderLayout.CENTER);

        main.add(bottom, BorderLayout.SOUTH);

        add(main);                                    // Add main panel to frame
    }

    public void actionPerformed(ActionEvent e) {
        // Insert button clicked
        if (e.getSource() == btnInsert) {
            insertStudent();

        // Display button clicked
        } else if (e.getSource() == btnDisplay) {
            displayStudents();

        // Reset button clicked
        } else if (e.getSource() == btnReset) {
            resetForm();
        }
    }

    void insertStudent() {
        // Validate empty fields
        if (txtId.getText().isEmpty() ||
            txtName.getText().isEmpty() ||
            txtAge.getText().isEmpty() ||
            txtCourse.getText().isEmpty() ||
            cmbGender.getSelectedIndex() == 0) {

            JOptionPane.showMessageDialog(this, "Please fill all fields!");
            return;
        }

        try {
            int age = Integer.parseInt(txtAge.getText()); // Convert age to integer

            // SQL insert statement
            String sql = "INSERT INTO student (student_id, name, age, course, gender) VALUES (?, ?, ?, ?, ?)";
            PreparedStatement ps = conn.prepareStatement(sql);

            ps.setString(1, txtId.getText());
            ps.setString(2, txtName.getText());
            ps.setInt(3, age);
            ps.setString(4, txtCourse.getText());
            ps.setString(5, cmbGender.getSelectedItem().toString());

            ps.executeUpdate();                           // Execute DB insert
            JOptionPane.showMessageDialog(this, "Student added successfully!");
            resetForm();                                  // Clear form

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Age must be a number!"); // Age input error

        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Error: " + ex.getMessage());
        }
    }

    void displayStudents() {
        try {
            // Create scrollable result set
            Statement st = conn.createStatement(ResultSet.TYPE_SCROLL_INSENSITIVE,
                                                ResultSet.CONCUR_READ_ONLY);

            ResultSet rs = st.executeQuery("SELECT * FROM student ORDER BY student_id");

            txtArea.setText("");                          // Clear display area

            // Header for table
            txtArea.append(String.format("%-15s %-25s %-8s %-30s %-10s\n",
                "STUDENT ID", "NAME", "AGE", "COURSE", "GENDER"));

            txtArea.append("==========================================================================================\n");

            // Display each row
            boolean hasData = false;
            int count = 0;

            while (rs.next()) {
                hasData = true;
                count++;

                txtArea.append(String.format("%-15s %-25s %-8d %-30s %-10s\n",
                    rs.getString("student_id"),
                    rs.getString("name"),
                    rs.getInt("age"),
                    rs.getString("course"),
                    rs.getString("gender")));
            }

            // If no records found
            if (!hasData) {
                txtArea.setText("\n          No student records found in database.");
            } else {
                txtArea.append("==========================================================================================\n");
                txtArea.append("Total Records: " + count);
            }

            rs.close();
            st.close();

        } catch (SQLException e) {
            JOptionPane.showMessageDialog(this, "Error: " + e.getMessage());
        }
    }

    void resetForm() {
        // Clear all fields
        txtId.setText("");
        txtName.setText("");
        txtAge.setText("");
        txtCourse.setText("");
        cmbGender.setSelectedIndex(0);
        txtArea.setText("");
    }

    void exitConfirmation() {
        // Exit confirmation dialog
        int choice = JOptionPane.showConfirmDialog(
            this,
            "Are you sure you want to exit?",
            "Exit Confirmation",
            JOptionPane.YES_NO_OPTION,
            JOptionPane.WARNING_MESSAGE
        );

        if (choice == JOptionPane.YES_OPTION) {
            try {
                if (conn != null && !conn.isClosed()) {
                    conn.close(); // Close DB connection
                }
            } catch (SQLException e) {
                e.printStackTrace();
            }
            System.exit(0); // Exit program
        }
    }

    public static void main(String[] args) {
        new StudentManagementSystem(); // Start the program
    }
}
