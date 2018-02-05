
1.	Initially we start with a web page for the student to register by taking the student’s details such as Name, Student ID and other personal details. Accordingly we are validating the user input fields.
 
![](https://github.com/Tvamshi13/CS5590MobileWebProgramming/blob/master/Lab%201/Home%20Page.png)
2.	Code snippet for validation

if( document.StudentRegistration.textnames.value == "" )
{
    alert( "Please provide your Name!" );
    document.StudentRegistration.textnames.focus() ;
    return false;
}

3.	Further the student proceeds by selecting the relevant education level, Term and the course the student is interested in.
4.	To acknowledge the user selection, we are displaying the above selected details as a prompt. In the form of “You have selected the following course, term and the education level.

![](https://github.com/Tvamshi13/CS5590MobileWebProgramming/blob/master/Lab%201/Course%20view%20page.png)

Code snippet of passing the selected data on to another page

document.getElementById('displayEducation').innerHTML = document.getElementById("Level_Education").value;
document.getElementById('displaySemester').innerHTML = document.getElementById("Semester").value;
document.getElementById('displayCareer').innerHTML = document.getElementById("Career_Option").value;

 
5.	Once the selection is done and submitted, the details of the course is displayed mentioning the Instructor’s name, Course description, pre-requisites if applies, number of credit hours, course duration. 

Code Snippet:
<form action="CourseInfo.html">
<input type="submit" onclick="showInput();" value="Submit Form" />
</form>

6.	This is displayed along with the available seats and the class capacity. The user is given the link to enrol for the course.
7.	Once the link is clicked, the success message of enrolment is displayed and the number of available seats after the current student’s enrolment.

![](https://github.com/Tvamshi13/CS5590MobileWebProgramming/blob/master/Lab%201/Image%20Success.png) 

8.	Further, we are also giving a visual representation of the course through an image, while the user clicks on the image, the syllabus and the related course materials that can be referred are being redirected to.
9.	Every time a user registers for the course, the number of available seats would be updated.
