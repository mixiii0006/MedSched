# MedSched: Room Scheduling System for FKIK Universitas Bengkulu

Web application for scheduling lectures and classrooms at the Faculty of Medicine and Health Sciences (FKIK), Universitas Bengkulu. Built for the Software Engineering Project (Proyek Perangkat Lunak) course, 2024.

## Problem

Lecture schedules and room usage were arranged manually every semester, so room conflicts were often discovered only after classes had started.

## Features

- Centralized management of lecturers, courses, modules, and rooms
- Maps courses to available rooms and shows which rooms are still free
- Room logs to monitor usage per room
- Printable schedule per room
- Role-based access for admin, operator, and lecturer
- Initial data import from CSV, so admins do not retype existing schedules

## Tech Stack

![Laravel](https://img.shields.io/badge/Laravel_11-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.2-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

Laravel 11, Laravel Breeze, Spatie Laravel Permission, DomPDF, MySQL, Tailwind CSS.

## Getting Started

```bash
git clone https://github.com/mixiii0006/MedSched.git
cd MedSched
composer install
npm install
cp .env.example .env
php artisan key:generate
# set DB_* values in .env
php artisan migrate --seed
npm run dev
php artisan serve
```
