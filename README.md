# Capstone 3: South Region Sales Analysis with Power BI

## About This Project
This Power BI report looks at EmporiUm's in-store sales in the South region
(Florida, South Carolina, and Texas) from 2022 to 2025. I made it for the
regional director, territory managers, and store managers.

This report covers in-store sales only. Online sales are not included.

## Report Pages
**Sales Overview**
- Line chart: sales by month
- Bar chart: sales by category
- Donut chart: sales by state
- Year slicer

**Top-Selling Books**
- Top 10 general books with authors (no textbooks)
- State slicer

## Key Findings
- Total store sales were $7,996,850.
- Sales grew 58% from 2024 to 2025.
- October 2025 was the best month, at about $385,000.
- Technology & Accessories was the top category, at about $5.7 million.
- Florida had the most sales (49%), then Texas (43%) and South Carolina (8%).
- The top-selling book was Harry Potter and the Sorcerer's Stone ($4,366.92).

## How I Cleaned the Data
- Removed the Category column from Store Sales because 53,282 rows had
  #N/A errors, and used the category from the Products table instead
- Used an inner join on Store ID to keep only the 24 South stores
- Split the book list into Title and Author columns
- Used a left join to add authors to the Products table

## Files
- Ahmed_Capstone3.pbix: Power BI report
- Capstone3_Sample_Sales.xlsx: sales data
- book_list.txt: book titles and authors

## Video
https://drive.google.com/file/d/1yiPN-UG_9T5b_XSRqktzVRqBN-1zf-DY/view?usp=sharing

## Image Source
Book cover: [Barnes & Noble](https://www.barnesandnoble.com/w/harry-potter-and-the-sorcerers-stone-j-k-rowling/1100036321)
