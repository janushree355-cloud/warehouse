# Warehouse Management System: Detailed Description

## Overview

The Warehouse Management System (WMS) is a web application that helps a business track and control the stock stored in its warehouse. It records what products are in stock, where they are kept, and when they come in or go out. It replaces manual registers and spreadsheets with a single, accurate, real-time record of inventory.

## Problem Statement

Many small and mid-sized warehouses still track stock on paper or in spreadsheets. This leads to wrong stock counts, missing items, overstocking, delayed orders and no record of who changed what. This project solves these problems by providing a central system where every stock movement is recorded and visible.

## How It Works

1. **Setup:** The admin adds products, categories, suppliers and storage locations (such as rack and bin numbers).
2. **Stock in:** When goods arrive, a purchase or inbound entry is created and the stock quantity increases.
3. **Stock out:** When goods are dispatched, a sales or outbound entry is created and the stock quantity decreases. The system blocks any entry that would make stock negative.
4. **Monitoring:** The dashboard shows current stock, low-stock alerts and recent movements.
5. **Reports:** Managers generate reports on stock levels, movement history and supplier activity.

## Key Features

- Product management with SKU, category, unit price and reorder level
- Supplier and customer management
- Inbound (goods received) and outbound (goods dispatched) entries
- Real-time stock quantity updates
- Storage location tracking by warehouse, rack and bin
- Low-stock alerts when quantity falls below the reorder level
- Complete stock movement history with date, user and quantity
- Role-based access for Admin, Manager and Staff
- Search, filter and sort across products and transactions
- Reports exportable as CSV or PDF
- Dashboard with charts for stock value, top-moving items and daily movement

## Technologies Used

- **Backend:** Python with Django and Django REST Framework
- **Frontend:** React
- **Database:** PostgreSQL (SQLite for development)
- **Authentication:** JWT token-based login
- **Testing:** pytest
- **CI/CD:** GitHub Actions

## Database Design

- **User:** name, email, role
- **Category:** name, description
- **Product:** SKU, name, category, unit price, reorder level
- **Supplier:** name, contact, address
- **Location:** warehouse, rack, bin
- **StockItem:** product, location, quantity
- **Transaction:** product, type (IN or OUT), quantity, user, timestamp, remarks

## Project Structure

- `backend/` contains the Django project, models, serializers, views and API routes
- `frontend/` contains the React pages and components (dashboard, products, stock, reports)
- `tests/` contains unit tests for the API and stock logic
- `.github/workflows/` contains the automated test workflow
- `README.md` contains setup and usage instructions

## Example API Endpoints

- `POST /api/auth/login/` logs a user in
- `GET /api/products/` lists products
- `POST /api/stock/in/` records goods received
- `POST /api/stock/out/` records goods dispatched
- `GET /api/stock/low/` lists items below reorder level
- `GET /api/reports/movements/` returns the movement history

## Security Features

- Password hashing and token-based authentication
- Role-based permissions on every endpoint
- Input validation to prevent invalid or negative quantities
- Audit trail showing who made each stock change
- Protection against SQL injection through the Django ORM

## Testing

The project includes tests that verify the following:

- Stock increases correctly on inbound entries
- Stock decreases correctly on outbound entries
- Outbound entries that exceed available stock are rejected
- Low-stock alerts trigger at the right level
- Users can access only what their role allows

## Limitations

- It supports one company and does not handle multiple tenants
- It does not include barcode or RFID scanning
- Stock is entered manually and not synced with external accounting software

## Future Enhancements

- Barcode and QR code scanning for faster entry
- Automatic purchase order generation when stock is low
- Multi-warehouse support with stock transfers
- Email and SMS alerts
- Demand forecasting using past sales data
- A mobile app for warehouse staff

## Use Cases

- Retail shops and wholesalers managing stock
- Small manufacturing units tracking raw materials
- Distribution centers monitoring inbound and outbound goods
- Academic mini-projects and portfolio demonstrations

## License

Released under the MIT License.

If you'd like, I can build this as a complete project file (a Django REST backend with a React frontend) that you can push to GitHub, like the earlier ones.
