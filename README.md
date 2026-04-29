# erp-stock-management

# Retail Inventory & Stock Management System

## The Problem
The company was still manually recording stock movements on physical stock cards. This made searching difficult and tracking older history extremely time-consuming. They had no real-time stock information since everything was done manually, so screening whether an item was in stock or not was a slow process. Stock adjustments were especially hard to pull, as they required tracking down each item's individual stock card.

## What I Built
For this company, the ERP system handles:
1. **Master Data** – the source of truth for items, suppliers, customers, warehouses, and user roles & management
2. **Transactions** – Purchase Orders, Purchasing, and Sales
3. **Inventory** – stock list, stock mutation, stock adjustments, and stock opname
4. **Reports** – Purchasing, Sales, and Stock Adjustment reports, with export capability to spreadsheet format when needed.

## Technical Architecture
- **Backend:** PHP with CodeIgniter 2, MySQL database
- **Server:** Ubuntu VPS, configured and maintained by me
- **Frontend:** HTML/CSS/JavaScript with (jQuery, AJAX, async/await)
- **Key Features:**
  - Real-time stock level tracking
  - Packaging group detail tracking
  - Purchase Order with purchasing fulfillment records
  - Sales records

## Why This Approach
At the time, CodeIgniter 2 was widely used by programmers, and PHP was already a proven language for web applications. The MVC architecture in CI2 made the application fast and modular, providing two key advantages:
1. It's easy to find additional programmers if the team needs to grow for future development.. Because the codebase is modular, development can be done in isolation without disrupting other modules.

## Screenshots
[To Be Added]

## What I Learned
- I learned from this project that building useful software often isn't about creating sophisticated applications, but about capturing what users actually need and aligning it with the company's internal procedures—that's what delivers the answers they're looking for.
- On the developer side, I discovered how much I enjoy working directly with users, collaborating to create products that genuinely help and solve their problems.
- On the technical side, I picked up many tools and techniques along the way to better serve user needs. One technique is I got to work with datatable with ten of thousands record loading, so the fastest to render the table is to load data via ajax, but benchmarking queries to measure that the database already optimized is also important   

