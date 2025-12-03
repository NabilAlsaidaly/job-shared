📦 Job Shared Package

A shared Laravel package that stores and manages the common Eloquent models and shared logic used across the Job Platform, specifically for:

job-app (User Application)

job-backoffice (Admin/Company Dashboard)

This package centralizes the data structure of the system to ensure consistency, maintainability, and clean architecture across multiple Laravel applications.

📁 Folder Structure
src/
└── Models/
├── Company.php
├── JobApplication.php
├── JobCategory.php
├── JobVacancy.php
├── Resume.php
└── User.php
composer.json
README.md

All models use the default Laravel namespace:

App\Models

This ensures full compatibility with all consuming Laravel applications without requiring any namespace changes.

🚀 Installation (Local Path Repository)

To install this shared package inside job-app or job-backoffice,
add the following to your project's composer.json:

"repositories": [
{
"type": "path",
"url": "../job-shared"
}
]

Then run:

composer require job/shared:@dev

Composer will automatically symlink the package, enabling real-time updates without needing to reinstall.

🧩 Usage

Import and use the shared models directly:

use App\Models\Company;
use App\Models\JobVacancy;
use App\Models\JobApplication;

$jobs = JobVacancy::with('company')->get();

Since the namespace matches the default Laravel structure, integration is seamless.

🎯 Purpose of This Package

This package exists to:

Centralize model definitions

Avoid code duplication across multiple Laravel applications

Ensure consistent database relations

Improve maintainability across the Job Platform

Support scalable multi-repository architecture

📝 Models Included
Model Purpose
Company Stores company profile and details
JobCategory Holds job categories (IT, Marketing, etc.)
JobVacancy Represents job posts created by companies
JobApplication Manages user applications
Resume Stores user CV/resume metadata
User Shared user entity across applications
⚡ Development Workflow

Changes made to this package reflect instantly in the consuming applications thanks to Composer’s path repository symlink.

If needed, regenerate autoload:

composer dump-autoload

📄 License

MIT License.

✔ Notes

No architectural changes were made to maintain system stability.

Safe to extend with Traits, DTOs, Services, or Helpers as needed.

Ideal foundation for a scalable multi-repo Laravel ecosystem.
