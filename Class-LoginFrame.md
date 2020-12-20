## Fields in the class

* private Dimension screen_size - the size of the screen
* private double fractionX - the X size of the frame
* private double fractionY - the Y size of the frame
* private JButton login - button to press when you entered ID and level
* private JTextArea textArea_id - take user id
* private JTextArea textArea_level - take the scenario
* private JLabel label_id - label with "ID"
* private JLabel label_level - label with "Level"
* private JLabel messagebox - message if the level is wrong
* private int login_framex - the size of the frame
* private int login_framey - the size of the frame
* private Ex2.SharedLevelBuffer sharedLevelBuffer - connecting between the level and the class
* private Lock lockscreen - locking the screen
* public Condition condition - if condition of the frame

## Constructor Summary

* LoginFrame(double X, double Y, Ex2.SharedLevelBuffer sharedLevelBuffer) - constructoe of the frame with ID and Level

## Method Summary

* void	actionPerformed(java.awt.event.ActionEvent e) - what happen when you make actions
* void	run() - the main function, locking the frame
