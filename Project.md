## Introduction

Binge Shopper is an android based application that connect sellers to large number of buyers and provide buyers with large number of products to choose from.The application enable sellers to list their products on an online platform through a dashboard.The buyer can search through a range of products available online listed by various seller. If a buyer likes a product, they can either add it into their wish list or can buy that product.

## Problem Statement
	
Sellers can have a large inventory of  goods but don’t have a large buyer base to who they can sell. Buyers who wish to buy a product might not know about a seller and the products they are selling. Also, they have limited description of products they wish to buy and need to go to local seller to buy that product. Local stores have limited reachability and can not be scaled to a very big audience. In order to bridge this gap between a seller and buyer we are proposing an android based solution.

## Proposed Solution

Our solution is to connect sellers to large number of buyers and provide buyers with large number of products to choose from through an android based application. The application will enable sellers to list their products on an online platform through a dashboard. The buyer can search through a range of products available online listed by various seller. If a buyer likes a product, they can either add it into their wish list or can buy that product.

## Potential Domain Objects

*  Product
*  Wishlist
*  Reviews
*  Transaction
*  Inventory
	
## Potential Human Users

* Seller
* Buyer
* Admin
* Anonymous
* Reviewer
	
## Goals User can Accomplish

* Sell products
* Buy products
* Search Products
* Review Products
* Add products to wish list
* Buyer/Seller/Reviewer can register and login.

## Relation with other Users

* Seller sells to multiple buyer.Seller can list products for anonymous users 
* Buyer can purchase products from sellers. Buyer Reviews Seller
* Admin can add or remove sellers.Admin can add or remove buyers

## User Relation with Domain Objects
* Buyer buys a product. Buyer adds product to wishlist.
* Reviewer reviews a product. Reviewer give ratings to a seller.
* Seller adds a product to the inventory. Seller sells a product.
* Admin can perform CRUD operations on orders.

## Domain Object Relation with other Domain Object
* Product undergoes a transaction when it is purchased/sold. Product is added to the inventory when the seller registers to sell the Product.
* Inventory count for a product decreases on each transaction.
* Product is added to the wishlist. Product receives a review.

## How API will be Used

https://developer.walmart.com

The API will be used to fetch data for buyers and sellers. If a seller wish to sell a product, they can search the product using the api. The seller can then list that product under their account along with the quantity they are selling. The buyer can search the products and can buy a product if any seller is selling it. Reviewer can review any product listed from the api.

