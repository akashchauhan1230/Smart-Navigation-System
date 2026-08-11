Smart Navigation System--

A web-based Indoor Navigation System designed to help visitors, students, faculty, and staff easily find routes to different locations within Rameshwaram Institute of Technology and Management (RITM), Lucknow.

The system provides a simple interface where users select their current location and desired destination, and the application displays the corresponding navigation route using predefined animated GIF route maps.

🚀 Project Overview--

The Smart Navigation System is developed to solve the problem of finding different locations inside a college campus.

Instead of manually asking for directions, users can:

Select their current position.
Select their desired destination.
Click Find The Route.
Wait while the route is generated.
View the predefined route animation in a new browser tab.

The project contains a landing page and a dedicated indoor navigation panel.

✨ Features--
🏫 College-specific indoor navigation
📍 Select current location
🎯 Select desired destination
🗺️ Predefined routes between campus locations
🎞️ Animated GIF-based route visualization
⏳ Route loading animation
🌐 Campus architecture video link
📱 Responsive webpage design
🎨 Animated and visually attractive UI
🔗 Navigation links to college-related pages
📚 College course and contact information
🏠 Home/Landing page
🧭 Dedicated indoor navigation panel
📍 Available Locations

The navigation panel currently provides locations such as:

Gate
A/C Section
Chairman Office
Director Office
MBA Department
College Canteen
Admission Cell
Girls Hostel
Tea Stall
Seminar

The available starting and destination locations are defined directly in the navigation interface.

🛠️ Technologies Used--
Technology	Purpose
HTML5	Structure of webpages
CSS3	Styling, animations and responsive design
JavaScript	Route selection and navigation logic
GIF	Route visualization
YouTube	Campus architecture reference

The current implementation primarily uses HTML, CSS, and JavaScript.

⚙️ How It Works

The navigation system generates a route identifier based on the selected starting point and destination.

For example:

Current Location: Gate
Destination: Canteen

Generated Route ID:
GateToCanteen

JavaScript then searches for the corresponding route GIF using this generated ID. If the route exists, a loading animation is displayed and the route image is opened in a new browser tab after a short delay.

Route Logic
var imageId = currentLocation + "To" + desiredLocation;

var relevantImage = document.getElementById(imageId);

This approach allows different predefined route animations to be connected to specific source and destination combinations.

🖥️ Website Pages
1. Home Page

The home page introduces the project and RITM College with options such as:

Apply Now
Explore Campus
About
Admissions
Courses
Contact

It also contains information about available courses, the project controller, and contact details.

2. Indoor Navigation Panel

The navigation page allows users to select:

Start Point
      ↓
Destination
      ↓
Find The Route
      ↓
Route Animation

It also provides a link to view campus architecture.

📂 Project Structure--

A typical project structure is:

Smart-Navigation-System/
│
├── index.html
├── page2.html
├── style.css
│
├── image/
│   ├── ritm logo.jpeg
│   ├── Front.jpg
│   ├── AdmissionToCanteen.gif
│   ├── AdmissionToASection.gif
│   ├── GateToCanteen.gif
│   ├── GateToAdmission.gif
│   ├── CanteenToGate.gif
│   ├── ChairmanToDirector.gif
│   ├── DirectorToAdmission.gif
│   └── ...other route GIFs
│
└── README.md

The HTML references a collection of route GIFs stored under the image/ directory.

▶️ How to Run--
Step 1: Clone the Repository
git clone https://github.com/your-username/smart-navigation-system.git
Step 2: Open the Project

Navigate to the project directory:

cd smart-navigation-system
Step 3: Run the Website

Open:

index.html

in any modern web browser.

You can also use VS Code Live Server for easier development.

🎯 Project Objective--

The main objective of this project is to provide a simple and user-friendly indoor navigation solution for a college campus.

It reduces the difficulty of locating important campus facilities by providing predefined visual routes between different locations.

🔮 Future Enhancements--

The project can be further improved by adding:

🗺️ Interactive campus map
📍 Real-time location tracking
📱 Progressive Web App support
🧭 Turn-by-turn navigation
🔎 Search functionality for campus locations
🏢 Floor-wise navigation
🚶 Shortest-path route calculation
📡 GPS/Bluetooth/QR-based positioning
🎤 Voice-guided navigation
🤖 AI-powered navigation assistance
🌓 Dark/light mode
📊 Admin panel for managing locations and routes
👨‍💻 Project Team
Project Controller

Er. Shyam Diwedi — Head of Department, Computer Science & Engineering

Project Team
Awanish Tiwari
Virendra Sharma
Rishi Gupta
Rishi Katiyar
Yogesh Goswami
Anand Singh

The team and controller are listed in the project's navigation page.

🏫 Institution--

Rameshwaram Institute of Technology and Management, Lucknow

The project interface identifies the institution as RITM and provides college-related navigation, admission, course, and contact information.

📸 Project Preview--

The project includes a college landing page and an indoor navigation interface where users can select their starting point and destination.

📄 License--

This project is developed for educational and academic purposes.

⭐ Acknowledgement--

We would like to thank Rameshwaram Institute of Technology and Management (RITM), Lucknow, and the project controller and team members for their guidance and contribution toward developing the Smart Navigation System.
