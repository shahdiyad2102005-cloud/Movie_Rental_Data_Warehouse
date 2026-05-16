# Movie Rental Data Warehouse Design

This project designs a data warehouse for a movie rental business using the Sakila OLTP database.

## Files

- `Movie_Rental_Data_Warehouse_Report.docx`: final report
- `homedata.sql`: SQL code for creating and loading the data warehouse
- `etl_movie_rental.ipynb`: simple ETL example using Python/Jupyter

## Source Database

The source OLTP database is `sakila`.

## Target Data Warehouse

The target data warehouse is `movie_rental_dw`.

## Main Tables

Dimensions:
- dim_date
- dim_customer
- dim_film
- dim_store
- dim_staff

Facts:
- fact_rental
- fact_payment
- fact_inventory