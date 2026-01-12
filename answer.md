# Q1. Role of Frontend (FE)

The Frontend of a web application is the client-side, consisting of everything a user sees and interacts with directly in their browser. Its role is divided into three primary functions:

## 1. User Interface
The Frontend is responsible for the visual presentation of the application. Using HTML,CSS,and JavaScript, it ensures that the application is Responsive the layout adjusts seamlessly to different screen sizes.

## 2. User Interaction
The FrontEnd handles how a user moves through the application. This includes
Interactivity:Handling button clicks, form inputs, and hover effects.
State Management: Updating the screen immediately when a user performs an action without necessarily reloading the entire page.
Input Validation: Checking that a user has entered a valid email address before even sending the data to the server.

## 3. Communication with Backend 
The Frontend does not store most data; instead, it requests it from the server.
API Calls: The FE uses protocols like HTTP to send requests to the Backend APIs.


# Q2. Role of Backend (BE)

The Backend is often called the "server-side" of an application. While the user never sees it, the backend is the engine that powers the entire experience, ensuring that data is processed correctly and stored safely.

## 1. Server-Side Processing
The backend is where the business logic lives. It takes the requests sent by the frontend and performs the necessary Work.

Logic Execution: It handles complex calculations, like figuring out taxes on a checkout page or filtering a search result.
API Management: It creates the endpoints that the frontend connects to so that data can flow back and forth.
Request Handling: It decides what should happen when a user clicks a button—for example, sending a confirmation email after a user signs up.

## 2. Database Handling
Without a backend, a website would have no "memory." The backend is responsible for talking to the database to manage all the app's information.

Data Storage: It saves everything from user profiles and passwords to blog posts and comments.
CRUD Operations: It performs four main tasks: Create, Read, Update, and Delete data.
Data Retrieval: When you log in, the backend searches the database to find your specific account and brings that info back to the screen.

## 3. Security and Authentication
Since the frontend code is public in the browser, the backend must act as the ultimate security guard to protect sensitive information.

Authentication: It verifies who a user is by checking their password or login token.
Authorization: It checks permissions to make sure a regular user can't access an "Admin" dashboard.
Data Protection: It encrypts sensitive data (like passwords) so that even if the database were hacked, the information would be unreadable.

# Q3. Business Logic
Business Logic is the set of custom rules that determine how data is created, stored, and changed.The business logic handles the "why" and the "how much." It is the translation of real-world business goals into computer code.

## Real-World Examples
1. E-commerce Pricing and Discounts
In an app like Myntra, the business logic doesn't just show a price calculates it based on specific rules. For example:
The Rule:If a user is a first-time buyer AND the item is from the 'Summer Collection,' apply a 20% discount.

2. Loyalty Rewards and Dynamic Offers
Food delivery apps use logic to keep users coming back.
If a user has ordered more than 5 times this month, offer them Free Delivery on their next 3 orders.

3. Banking and Loan Approvals
Financial apps rely heavily on logic for safety and eligibility.
A user cannot transfer Huge Amount in a single transaction if their account is less than 30 days old.

# Q4. Client–Server Model
The Client-Server Model is the basic structure that makes the internet work.

## 1. Client
The Client is the "requester." In web development, this is usually the user’s web browser.
It is the interface that the user interacts with.

## 2. Who is the Server?
The Server is the "provider." It is a powerful computer the backend that stays on 24/7, waiting for requests.
It stores the website’s files, images, and the database.
It processes the logic.

## 3. How Communication Happens
The communication between them is called the Request-Response.

The Request: When you type a URL or click a button, the Client sends a Request usually via an API over the internet.
The Processing: The Server receives this request, understands what is needed and gathers the data.
The Response: The Server sends a Response back to the Client.
Clarification on your draft:
You mentioned: "client here is the user... and server here is the backend."

# Q5. Three-Tier Architecture
The 3-Tier Architecture is a software design pattern where the application is broken down into three logical and physical layers. This separation ensures that each part of the app can be developed, updated, and scaled independently.

## 1. Presentation Layer (Frontend)
This is the top level of the application. It is the interface that users interact with directly.
Role: To display information to the user and collect user inputs.
Technologies: Built using HTML, CSS, and JavaScript frameworks.
Communication: It never talks directly to the database it only communicates with the Application Layer.

## 2. Application Layer (Logic/Backend)
This is the middle tier, often called the Business Logic Layer. It acts as the brain of the operation.
Role: It processes the commands, makes logical decisions, and performs calculations. It moves and processes data between the two layers surrounding it.
Technologies: Built using languages like Python, Node.js, or Java.
Communication: It receives requests from the Presentation Layer and sends queries to the Data Layer.

## 3. Data Layer (Database)
This is the bottom tier, where all the information is stored and managed.
Role: It consists of database servers where information is kept in a persistent way.
Technologies: Uses databases like PostgreSQL, MongoDB, or MySQL.

# Q6. JavaScript as a Backend Language
While JavaScript was originally built for browsers, the creation of Node.js allowed it to move to the server-side. It is now one of the most popular choices for backend development.

## 1. Performance 
JavaScript is built on Google V8 engine, which translates code into machine language incredibly fast.
Non-blocking I/O: It can handle thousands of concurrent connections at the same time without waiting for one task to finish before starting the next. This makes it perfect for real-time apps like chat or streaming.

## 2. Unified Ecosystem
Using JavaScript for both the frontend and backend is a huge advantage for developers.
Developers can use the same language, tools, and logic across the entire application.
NPM (Node Package Manager): This is the world’s largest software registry, giving developers access to millions of pre-built packages to add features instantly.

## 3. Popular Backend Frameworks
Frameworks make building backends faster by providing a ready-made structure.
Express.js: The most popular,minimalist framework for building web servers.
NestJS: A more structured framework used for large-scale,enterprise applications.
A framework focused specifically on providing the highest possible speed with the least overhead.