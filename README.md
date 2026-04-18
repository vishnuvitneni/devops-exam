from selenium import webdriver

from selenium.webdriver.common.by import By

from selenium.webdriver.edge.service import Service

import time

# Path to msedgedriver.exe

service = Service(r"C:\Users\Zainul Amaan\Documents\devopslab\msedgedriver.exe")

# Create driver

driver = webdriver. Edge(service=service)

# Open Google

driver.get("https://www.google.com") time.sleep(2)

# Find search box

search_box = driver.find_element(By.NAME, "q") print("Search box element found:", search_box)

# close browser

driver.quit()

IExperiment No- 10
AIM:
Inspecting a Web Element in Google Homepage Using Selenium in Edge Browser
Objective: To understand and implement Selenium WebDriver to open Microsoft Edge, navigate to Google’s homepage, and inspect a web element.
Requirements:
	Python installed on the system
	Microsoft Edge browser
	Edge WebDriver (compatible with your Edge version)
	Selenium library installed (pip install selenium)
Theory: Selenium is an open-source automation tool used for testing web applications. It supports multiple programming languages and browsers. Web elements on a webpage can be identified using various locators such as ID, Name, XPath, and CSS Selector.
Steps to Perform:
1.	Setup Environment:
Install Python and ensure it is added to the system PATH.
Install Selenium using:
pip install selenium
Download the Edge WebDriver from Microsoft Edge WebDriver and place it in a known directory.
2.	Write a Python Script:
Open a text editor or IDE and write the following script:
from selenium import webdriver
from selenium.webdriver.common.by import By
import time

# Set up Edge WebDriver path
driver = webdriver.Edge(executable_path="path_to_msedge_driver")

# Open Google homepage
driver.get("https://www.google.com")
time.sleep(2)

# Inspect the search box element
search_box = driver.find_element(By.NAME, "q")
print("Search box element found:", search_box)

# Close the browser
driver.quit()
3.	Run the Script:
Replace path_to_msedge_driver with the actual path of your Edge WebDriver.
Save the script as selenium_test.py and run it using:
python selenium_test.py
The script will open the Edge browser, navigate to Google, identify the search box, and print details about it.
Observations:
The script should launch the browser and navigate to Google.
It should locate the search box element and print its details.
The browser should close after execution.
Result: Students will successfully automate the process of inspecting a web element in Google using Selenium with Edge.
 
Experiment No- 11
AIM:	
Automating Facebook Login using Selenium
Objective:
To automate the login process of Facebook using Selenium WebDriver in Python and display the homepage.

Requirements:
1.	Python installed on the system.
2.	Selenium library installed (pip install selenium).
3.	WebDriver (ChromeDriver/EdgeDriver) installed.
4.	Microsoft Edge browser installed.
5.	A valid Facebook account for testing.

Procedure:
Step 1: Install Selenium	
Ensure that Selenium is installed by running the following command:
pip install selenium
Step 2: Download Edge WebDriver
Download the Edge WebDriver compatible with your browser version from:
https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/
Place the WebDriver in a known directory (e.g., C:\WebDriver\msedgedriver.exe).
Step 3: Write the Python Script
Create a new Python script (facebook_login.py) and add the following code:
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
import time

# Set up Edge WebDriver
EDGE_DRIVER_PATH = "C:\\WebDriver\\msedgedriver.exe"
options = webdriver.EdgeOptions()
driver = webdriver.Edge(executable_path=EDGE_DRIVER_PATH, options=options)

# Open Facebook Login Page
driver.get("https://www.facebook.com/")
time.sleep(3)  # Allow page to load

# Locate the email and password fields
email_field = driver.find_element(By.ID, "email")
password_field = driver.find_element(By.ID, "pass")
login_button = driver.find_element(By.NAME, "login")

# Enter credentials
email_field.send_keys("your_email@example.com")  # Replace with your email
password_field.send_keys("your_password")  # Replace with your password

# Click login
login_button.click()
time.sleep(5)  # Wait for login process

# Verify login success by checking homepage URL
if "facebook.com" in driver.current_url:
    print("Login successful! Facebook homepage loaded.")
else:
    print("Login failed. Check credentials.")

# Close the browser
driver.quit()
Step 4: Run the Script
Execute the script by running:
python facebook_login.py
Observations:
	The browser should open and navigate to Facebook.
	Credentials should be entered automatically.
	If login is successful, the Facebook homepage should be displayed.
	The script prints a success or failure message.










 
Experiment No- 12
AIM:
Testing Web Elements on Google Homepage Using Selenium


Objective: To automate web testing using Selenium by identifying and interacting with web elements on the Google homepage.
Requirements:
	Python (latest version)
	Selenium WebDriver
	Microsoft Edge Browser and Edge WebDriver
Installation Steps:
1.	Install Selenium using pip:
pip install selenium
2.	Download and set up Microsoft Edge WebDriver compatible with your browser version from: https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/
3.	Ensure the WebDriver executable is placed in a directory included in the system PATH.
Experiment Steps:
1.	Import Required Modules:
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
            import time
2.	Launch Microsoft Edge and Open Google Homepage:
driver = webdriver.Edge()
driver.get("https://www.google.com")
            driver.maximize_window()
3.	Identify and Test Web Elements:
Google Search Box:
search_box = driver.find_element(By.NAME, "q")
search_box.send_keys("Selenium Web Testing")
search_box.send_keys(Keys.RETURN) time.sleep(3)
Google Search Button (Optional as pressing RETURN in search box works):
search_button = driver.find_element(By.NAME, "btnK")
print("Google Search button found.")
Google Apps Button:
apps_button = driver.find_element(By.CLASS_NAME, "gb_D")
print("Google Apps button located.")
Sign-in Button:
sign_in_button = driver.find_element(By.LINK_TEXT, "Sign in")
print("Sign-in button located.")
Footer Elements:
footer_links = driver.find_elements(By.TAG_NAME, "a")
for link in footer_links:
    	print(link.text, "->", link.get_attribute("href"))
4.	Close the Browser:
driver.quit()
Expected Outcome: 
	Open the Google homepage in the Edge browser.
	Identify and interact with web elements using Selenium.
	Automate a simple Google search.
	Extract and print footer links.



Experiment No- 13
AIM:	
Lab Experiment: Basic Docker Commands


Objective: 
To understand and execute fundamental Docker commands for containerization, image management, and container lifecycle operations.
Prerequisites:
	Basic knowledge of Linux commands
	Docker installed on the system
Lab Setup:
	Ensure that Docker is installed by running:
docker --version
Experiment Steps:
Step 1: Verify Docker Installation
Run the following command to check if Docker is installed correctly:
docker --version
Output example:
Docker version 20.10.12, build e91ed57
Step 2: Pull an Image from Docker Hub
Download an official image (e.g., Ubuntu) from Docker Hub:
docker pull ubuntu
Verify the downloaded image:
docker images
Step 3: Run a Container
Start a container from the Ubuntu image:
docker run -it ubuntu
This command starts an interactive shell inside the container. Exit the container using:
exit
Step 4: List Running Containers
To view active containers:
docker ps
To view all containers (including stopped ones):
docker ps -a
Step 5: Restart and Stop a Container
Find the container ID using docker ps -a and use it to restart:
docker start <container_id>
Stop the container:
docker stop <container_id>
Step 6: Remove a Container and Image
Remove a stopped container:
docker rm <container_id>
Remove an image:
docker rmi ubuntu
Step 7: Create and Use a Dockerfile
Create a file named Dockerfile and add the following content:
FROM ubuntu
RUN apt-get update && apt-get install -y curl
CMD ["echo", "Hello, Docker!"]
Build the image:
docker build -t mycustomimage .
Run the container:
docker run mycustomimage
Expected output:
Hello, Docker!
Conclusion: This lab introduced basic Docker commands for managing containers and images. Students should now be able to perform fundamental operations in Docker.




















































Experiment No- 14
AIM:	
Deploying a Simple HTML Webpage using Docker

Objective: To understand and implement Docker containerization by deploying a simple HTML webpage using Docker.
Prerequisites:
	Basic knowledge of HTML and Docker
	Docker installed on the system
Experiment Steps:
Step 1: Create a Simple HTML File
1.	Open a text editor and create a new file named index.html.
2.	Add the following HTML content:
3.	<!DOCTYPE html>
4.	<html>
5.	<head>
6.	    <title>Hello, World!</title>
7.	</head>
8.	<body>
9.	    <h1>Hello, World!</h1>
10.	</body>
</html>
11.	Save the file in a new directory (e.g., docker-webpage).
Step 2: Create a Dockerfile
1.	In the same directory, create a file named Dockerfile (without any extension).
2.	Add the following content to the Dockerfile:
3.	# Use an official Nginx image as the base image
4.	FROM nginx:latest
5.	
6.	# Copy the HTML file to the Nginx default directory
7.	COPY index.html /usr/share/nginx/html/index.html
8.	
9.	# Expose port 80
EXPOSE 80
10.	Save the file.
Step 3: Build the Docker Image
1.	Open a terminal or command prompt and navigate to the docker-webpage directory.
2.	Run the following command to build the Docker image:
docker build -t my-html-app .
Step 4: Run the Docker Container
1.	Use the following command to start a container from the built image:
docker run -d -p 8080:80 my-html-app
2.	This maps port 80 of the container to port 8080 of the local machine.
Step 5: View the Webpage
1.	Open a web browser and enter the following URL:
http://localhost:8080
2.	You should see the message "Hello, World!" displayed.
Step 6: Stop and Remove the Container (Optional)
	To stop the container, run:
	docker ps   # To find the running container ID
docker stop <container_id>
	To remove the container, run:
docker rm <container_id>
Conclusion: 
In this lab, we successfully built and ran a Docker container to serve a simple HTML webpage using Nginx. This experiment demonstrates the power of containerization in deploying web applications efficiently.






































Experiment No- 15
AIM:	
Building a Docker Image Based on Alpine with Nano Installed


Objective: 
To build a Docker image using the official Alpine Linux image that includes the Nano text editor and to verify its functionality by running a container.
Prerequisites:
1.	A system with Docker installed.
2.	Basic understanding of Docker commands.
3.	Internet connectivity to pull the Alpine image.
 
Step 1: Create a Dockerfile
Create a new directory for the project and navigate into it:
mkdir alpine-nano && cd alpine-nano
Create a Dockerfile inside this directory and add the following content:
# Use the official Alpine image as base
FROM alpine:latest

# Install Nano text editor
RUN apk add --no-cache nano

# Set the default command to launch a shell
CMD ["/bin/sh"]
Save and close the file.
 
Step 2: Build the Docker Image
Run the following command to build the Docker image:
docker build -t alpine-nano .
This command:
	Downloads the latest Alpine Linux image.
	Installs Nano.
	Tags the image as alpine-nano.
 
Step 3: Run a Container from the Image
Start a container using the newly built image:
docker run -it --name nano-container alpine-nano
This command:
	Runs the container interactively (-
