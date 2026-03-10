## 🚗🛠️ Vehicle Service Management System – Django + Python 

A Vehicle Service Management System is a web application used by vehicle service centers to manage customers, vehicles, service records, and billing.

This project is built using:

Python

Django

SQLite (default) or MySQL

HTML

CSS

It helps garages and service centers manage vehicle repairs, service history, and payments.

## 1️⃣ Purpose of Vehicle Service Management System

The system helps manage:

Customer details

Vehicle information

Service records

Service requests

Billing and payment

Example service record:

Customer: Rahul
Vehicle: Honda City
Service: Oil Change
Cost: ₹2500
Status: Completed

## 2️⃣ Types of Users

1️⃣ Admin

Admin manages the system.

Admin functions:

Add mechanics

Manage customers

Manage services

View service records

Generate reports

2️⃣ Mechanic / Staff

Mechanics can:

View assigned service tasks

Update service status

Add repair details

Example:

Vehicle: MH12AB1234
Service: Brake Repair
Status: In Progress

3️⃣ Customer

Customers can:

Register account

Add vehicle details

Book service appointment

View service history

Example booking:

Vehicle: Swift
Service Type: Engine Check
Appointment Date: 15-03-2026

## 3️⃣ System Architecture

The project follows Django MVC (MTV) architecture.

In Django it is called Model–Template–View (MTV).

Browser
   │
   │
Views (Python logic)
   │
   │
Models (Database tables)
   │
   │
Database
   │
Templates (HTML UI)

Components:

Model → Database structure

View → Business logic

Template → User interface

## 4️⃣ Project Structure

Typical Django project structure:

vehicle_service_management
│
├── manage.py
├── vehicle_service
│
├── service_app
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│
├── templates
│   ├── login.html
│   ├── dashboard.html
│   ├── service_booking.html
│
└── static
    ├── css
    └── images

## 5️⃣ Database Design

Customers Table

Customers
-----------
CustomerId
Name
Phone
Email
Address

Vehicles Table

Vehicles
---------
VehicleId
CustomerId
VehicleNumber
Model
Brand
Year

Services Table

Services
---------
ServiceId
ServiceName
Cost
Description

ServiceRequests Table

ServiceRequests
----------------
RequestId
VehicleId
ServiceId
Date
Status

Payments Table

Payments
---------
PaymentId
RequestId
Amount
PaymentDate

## 6️⃣ ER Diagram

Customers
   |
   | (1)
   |
   |------< Vehicles

Vehicles
   |
   | (1)
   |
   |------< ServiceRequests
               |
               |
             Services

Meaning:

One customer → many vehicles

One vehicle → many service requests

## 7️⃣ Create Django Project (Step-by-Step)

Step 1 – Install Django
pip install django
Step 2 – Create Project
django-admin startproject vehicle_service
Step 3 – Create App
python manage.py startapp service_app
Step 4 – Run Server
python manage.py runserver

Open browser:

http://127.0.0.1:8000

## 8️⃣ Example Model (models.py)

Example Vehicle model:

from django.db import models

class Vehicle(models.Model):
    vehicle_number = models.CharField(max_length=20)
    brand = models.CharField(max_length=50)
    model = models.CharField(max_length=50)
    year = models.IntegerField()

    def __str__(self):
        return self.vehicle_number

## 9️⃣ Create Database Tables

Run migrations:

python manage.py makemigrations
python manage.py migrate

## 🔟 Admin Panel

Create admin user:

python manage.py createsuperuser

Login admin panel:

http://127.0.0.1:8000/admin

Admin can manage:

Customers

Vehicles

Services

Requests

## 1️⃣1️⃣ System Features

✔ Customer registration
✔ Vehicle management
✔ Service booking
✔ Service status tracking
✔ Payment management
✔ Admin dashboard

## 1️⃣2️⃣ Real-World Usage

Vehicle service management systems are used by:

Car service centers

Bike repair shops

Automobile workshops

Vehicle maintenance companies

Examples:

Maruti Suzuki service centers

Tata Motors workshops

## ✅ Simple Explanation

A Vehicle Service Management System using Django and Python is a web application that helps service centers manage customers, vehicles, service requests, and billing using a database.