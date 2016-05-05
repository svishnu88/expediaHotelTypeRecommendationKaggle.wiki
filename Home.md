Welcome to the expediaHotelTypeRecommendationKaggle wiki!

Edit 1 : Added by Neha

It is a classification problem as in user will book the hotel or not and clustering in the way hotel from which hotel_cluster user will book.

Target Column : hotel_cluster

Modelling techniques that can be implemented:

1. K-means Clustering : We can give top 5 hotel cluster for each search query
2. Naive-Base Classification : We can give top 5 hotel cluster for each search query
3. K-Nearest Neighbor Algorithm : We can give top 5 hotel cluster for each search query
4. Random Forest Classification : It gives the final hotel cluster for a particular search query

List of significant variables for modelling :

1. date_time stamp: We can extract month to incorporate the effect of seasonality
2. date_time stamp: We can create a column whether weekend is included in the time of stay
3. Length of Stay : srch_co - srch_ci 
4. Booking window : srch_ci - date_time
5. srch_adults_cnt
6. srch_children_cnt
7. srch_rm_cnt
8. srch_destination_type_id
9. is_booking/ cnt  : Need to think about these two variables , how to transform them for using in modelling as these variables are not present in test data(it has only booking data)
10. hotel_continent
11. hotel_country
12. hotel_market
13. user_location_country
14.orig_destination_distance
15. user_location_region
16. user_location_city
17. is_mobile
18. is_package
19. orig_destination_distance : We need to make bins for this as variance is very high for this column
20. channel

We can work around these variables to come with the final solution.