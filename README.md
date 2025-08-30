<h1 align="center" style="font-size: 3em; color:#D35400;">
  🍽️ Restaurant Management System
</h1>

<p align="center" style="font-size: 1.2em; color:#444;">
  A <b>Java + MySQL based restaurant automation system</b> to streamline 
  customer ordering, chef operations, waiter tasks, and admin management.
</p>

<p align="center" style="font-size: 1.1em; font-style: italic; color:#666;">
  👨‍🍳 Customer → Chef → Waiter → Admin — Seamlessly managed on one platform.
</p>

---

<h2 style="color:#D35400;">✨ Features</h2>

<ul style="font-size: 1.1em; line-height: 1.8;">
  <li>🧑‍💻 <b>Customer Panel</b> – Browse menu & place food orders via screen</li>
  <li>👨‍🍳 <b>Chef Dashboard</b> – Receive orders in real-time and update status</li>
  <li>🧑‍🍽️ <b>Waiter Panel</b> – View ready orders and serve food</li>
  <li>🛠️ <b>Admin Panel</b> – Full <b>CRUD operations</b> on menu items (add, update, delete, view)</li>
  <li>📦 <b>Database Integration</b> – Orders, menu, and user roles stored in MySQL</li>
</ul>

---

<h2 style="color:#D35400;">🛠️ Tech Stack</h2>

<table style="border: 2px solid #ddd; border-radius: 10px; padding: 10px; width:100%;">
<tr>
  <td><b>Language</b></td>
  <td>☕ Java</td>
</tr>
<tr>
  <td><b>Database</b></td>
  <td>🐬 MySQL</td>
</tr>
<tr>
  <td><b>UI</b></td>
  <td>🖥️ Java Swing / JavaFX (screen-based interactions)</td>
</tr>
<tr>
  <td><b>Others</b></td>
  <td>📡 JDBC for database connectivity</td>
</tr>
</table>

---

<h2 style="color:#D35400;">🚀 Getting Started</h2>

<b>🔹 Prerequisites</b>  
✔ Java JDK (>= 17 recommended)  
✔ MySQL Database  
✔ MySQL Connector/J (JDBC Driver)  

<b>🔹 Setup Instructions</b>  

```bash
# 1. Clone the repository
git clone https://github.com/shubham1singh23/Restaurant-Management-System.git
cd Restaurant-Management-System

# 2. Import database
# Create a MySQL schema (e.g., restaurantdb)
# Import provided SQL file into MySQL

# 3. Configure DB connection
# Update DB username/password in the Java code (JDBC config)

# 4. Compile and run
javac Main.java
java Main
