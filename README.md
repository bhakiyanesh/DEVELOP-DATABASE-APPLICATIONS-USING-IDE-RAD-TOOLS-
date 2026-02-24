# DEVELOP-DATABASE-APPLICATIONS-USING-IDE-RAD-TOOLS-
# AIM: 
To develop a sample Database Application using IDE/RAD Tools. 
# PROCEDURE: 
✓ Open you Microsoft Visual Studio 2010, 2012 or higher, or just your Microsoft Visual Basic .Net. 

✓ Create a new project (select File and New Project). For visual studio user: (select Visual Basic 
then Windows Form Application). 

✓ Here is the sample form layout or design. Feel free to design your form. We need to add the 
following controls: 

➢ 2 labels 

➢ 2 textboxes 

➢ 2 buttons 

➢ 1 checkbox. 

✓ The PROGRAM will first validate the input of the user, the user must enter a username and password 
or else a message will appear that will notify the user that username and password field is required. 

✓ The PROGRAM will then match or compare the user input to the criteria of the PROGRAM. The 
username must be admin and password must also be admin which means that the username and 
password combination must be admin or else a message will prompt you that your username and 
password is incorrect. 

✓ To clear the username and password field, kindly double click the Reset button and paste the code 
below. 


TextBox1.Clear() 

TextBox2.Clear() 

✓ Additional feature of this PROGRAM is to allow the user to view or to make its password visible 
or in simplest explanation is to view what you are typing in the password field. Kindly double click 
the Show password checkbox and paste the line of codes below. 

# PROGRAM: 
```
If TextBox1.Text = "" Then 
MessageBox.Show("Please enter username") 
TextBox1.Focus() 
Exit Sub 
 
ElseIf TextBox2.Text = "" Then 
MessageBox.Show("Please enter password") 
TextBox2.Focus() 
Exit Sub 
End If 
If TextBox1.Text = "admin" And TextBox2.Text = "admin" Then 
MessageBox.Show("welcome admin") 
Else 
MessageBox.Show("incorrect username or password") 
End If 
If CheckBox1.Checked = True Then 
TextBox2.PasswordChar = "" 
Else 
TextBox2.PasswordChar = "*" 
End If 
 ```
  
 
 
 
# OUTPUT: 

<img width="371" height="193" alt="image" src="https://github.com/user-attachments/assets/f4aa8995-9e81-4442-b36b-bc220fae00ce" />

<img width="379" height="210" alt="image" src="https://github.com/user-attachments/assets/5860db13-698d-4d33-938e-9196f534d03b" />

  
# RESULT: 
Thus, developing a sample Database Application using IDE/RAD Tools has been completed 
successfully.
