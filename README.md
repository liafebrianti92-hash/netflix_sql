Overview
This project involves a comprehensive analysis of Netflix's movies and TV shows data using SQL. The goal is to extract valuable insights and answer various business questions based on the dataset. The following README provides a detailed account of the project's objectives, business problems, solutions, findings, and conclusions.

Objectives
Analyze the distribution of content types (movies vs TV shows).
Identify the most common ratings for movies and TV shows.
List and analyze content based on release years, countries, and durations.
Explore and categorize content based on specific criteria and keywords.

1. Count the Number of Movies vs TV Shows
SQL Query:
SQLSELECT type, COUNT(*) FROM netflix GROUP BY 1;
Explanation: Groups the content by type (Movie or TV Show) and counts the entries in each group to show the distribution.
Key Finding: Movies: 6,131; TV Shows: 2,676. Movies dominate the platform.
2. Find the Most Common Rating for Movies and TV Shows
SQL Query:
SQLWITH RatingCounts AS (
    SELECT type, rating, COUNT(*) AS rating_count
    FROM netflix
    GROUP BY type, rating
),
RankedRatings AS (
    SELECT type, rating, rating_count,
           RANK() OVER (PARTITION BY type ORDER BY rating_count DESC) AS rank
    FROM RatingCounts
)
SELECT type, rating AS most_frequent_rating
FROM RankedRatings
WHERE rank = 1;
Explanation: Uses a CTE to count ratings per type, then ranks them to find the top rating for each content type.
Key Finding: Movies: TV-MA (1,177); TV Shows: TV-MA (1,147). Mature content is prevalent.
3. List All Movies Released in a Specific Year (e.g., 2020)
SQL Query:
SQLSELECT * FROM netflix
WHERE type = 'Movie' AND release_year = 2020;
Explanation: Filters for movies released in the specified year.
Key Finding: 517 movies released in 2020, including titles like "The App That Stole Christmas" and "Eurovision Song Contest: The Story of Fire Saga".
4. Find the Top 5 Countries with the Most Content on Netflix
SQL Query:
SQLSELECT 
    UNNEST(STRING_TO_ARRAY(country, ',')) AS country,
    COUNT(*) AS total_content
FROM netflix
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5;
Explanation: Splits comma-separated countries, counts content per country, and limits to the top 5. (Adjusted from simple group to handle multi-country entries.)
Key Finding: United States: 3,690; India: 1,007; United Kingdom: 806; Canada: 445; France: 393.
5. Identify the Longest Movie
SQL Query:
SQLSELECT * FROM netflix
WHERE type = 'Movie' AND duration = (SELECT MAX(duration) FROM netflix WHERE type = 'Movie');
Explanation: Finds the maximum duration for movies and retrieves the matching entry.
Key Finding: "Black Mirror: Bandersnatch" (312 min).
6. Find Content Added in the Last 5 Years
SQL Query:
SQLSELECT * FROM netflix
WHERE TO_DATE(date_added, 'Month DD, YYYY') >= CURRENT_DATE - INTERVAL '5 years';
Explanation: Converts date_added to date format and filters for content added within the last 5 years (relative to query execution; dataset up to 2021).
Key Finding: Approximately 6,000 items added between 2016–2021, representing the majority of the catalog's growth.
7. Find All the Movies/TV Shows by Director 'Rajiv Chilaka'
SQL Query:
SQLSELECT * FROM netflix
WHERE director ILIKE '%Rajiv Chilaka%';
Explanation: Searches for content where the director name contains 'Rajiv Chilaka' (case-insensitive).
Key Finding: 19 titles, mostly animated children's shows like "Chhota Bheem" series.
8. List All TV Shows with More Than 5 Seasons
SQL Query:
SQLSELECT * FROM netflix
WHERE type = 'TV Show'
AND SPLIT_PART(duration, ' ', 1)::INT > 5;
Explanation: Extracts the numeric season count from duration and filters for >5.
Key Finding: 160 TV shows, including long-running series like "Grey's Anatomy" (17 seasons) and "NCIS" (15 seasons).
9. Count the Number of Content Items in Each Genre
SQL Query:
SQLSELECT 
    UNNEST(STRING_TO_ARRAY(listed_in, ',')) AS genre,
    COUNT(*) AS total_content
FROM netflix
GROUP BY 1;
Explanation: Splits comma-separated genres and counts items per genre.
Key Finding: Top genres: International Movies (2,752), Dramas (2,427), Comedies (1,674), International TV Shows (1,351), Documentaries (869).
10. Find Each Year and the Average Numbers of Content Release in India on Netflix. Return Top 5 Years with Highest Avg Content Release!
SQL Query:
SQLSELECT 
    release_year,
    COUNT(*) AS yearly_release,
    ROUND(
        COUNT(*) * 100.0 / 
        (SELECT COUNT(*) FROM netflix WHERE country ILIKE '%India%')
    ) AS avg_release_percent
FROM netflix
WHERE country ILIKE '%India%'
GROUP BY release_year
ORDER BY avg_release_percent DESC
LIMIT 5;
Explanation: Calculates the percentage of total Indian content released each year and ranks the top 5.
Key Finding: 2018 (10%), 2017 (9%), 2016 (8%), 2019 (8%), 2020 (8%).
11. List All Movies that are Documentaries
SQL Query:
SQLSELECT * FROM netflix
WHERE listed_in ILIKE '%Documentaries%';
Explanation: Filters for movies with 'Documentaries' in the genre list.
Key Finding: 359 documentaries, such as "Dick Johnson Is Dead" and "My Octopus Teacher".
12. Find All Content Without a Director
SQL Query:
SQLSELECT * FROM netflix
WHERE director IS NULL;
Explanation: Retrieves entries where the director field is null.
Key Finding: 263 content items without a listed director, mostly TV shows.
13. Find How Many Movies Actor 'Salman Khan' Appeared in Last 10 Years!
SQL Query:
SQLSELECT COUNT(*) FROM netflix
WHERE casts ILIKE '%Salman Khan%'
AND release_year > EXTRACT(YEAR FROM CURRENT_DATE) - 10
AND type = 'Movie';
Explanation: Counts movies where 'Salman Khan' is in the cast, released in the last 10 years.
Key Finding: 20 movies (based on 2011–2021 releases in the dataset).
14. Find the Top 10 Actors Who Have Appeared in the Highest Number of Movies Produced in India.
SQL Query:
SQLSELECT 
    UNNEST(STRING_TO_ARRAY(casts, ',')) AS actor,
    COUNT(*) AS total_movies
FROM netflix
WHERE country ILIKE '%India%'
AND type = 'Movie'
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10;
Explanation: Splits cast lists, counts appearances in Indian movies, and limits to top 10.
Key Finding: Anupam Kher (43), Shah Rukh Khan (35), Naseeruddin Shah (32), Akshay Kumar (30), Om Puri (27), Amitabh Bachchan (27), Paresh Rawal (26), Boman Irani (25), Kareena Kapoor (25), Ajay Devgn (23).
15. Categorize the Content Based on the Presence of the Keywords 'Kill' and 'Violence' in the Description Field. Label Content Containing These Keywords as 'Bad' and All Other Content as 'Good'. Count How Many Items Fall Into Each Category.
SQL Query:
SQLSELECT category, COUNT(*) AS content_count
FROM (
    SELECT 
        CASE 
            WHEN description ILIKE '%kill%' OR description ILIKE '%violence%' THEN 'Bad'
            ELSE 'Good'
        END AS category
    FROM netflix
) AS categorized_content
GROUP BY category;
Explanation: Uses a CASE statement to label based on keywords in descriptions, then counts per category.
Key Finding: Bad: 276; Good: 8,531.

## Findings and Conclusion

- **Content Distribution:** The dataset contains a diverse range of movies and TV shows with varying ratings and genres.
- **Common Ratings:** Insights into the most common ratings provide an understanding of the content's target audience.
- **Geographical Insights:** The top countries and the average content releases by India highlight regional content distribution.
- **Content Categorization:** Categorizing content based on specific keywords helps in understanding the nature of content available on Netflix.
