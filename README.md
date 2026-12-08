## American Cinema Trends from 1976 to 2026

### Description
Utilizing the OMDb API (the Open Movie Database API) and Box Office Mojo's Domestic Box Office calendar gross tables, I collected data from the top 50 films of 1976, 1986, 1996, 2006, 2016, and 2026 to assess what American audiences were most interested in watching over the past 50 years and speculate how that might reflect aspects of contemporaneous American culture. The dataset that I created contains: movie titles, year of release, MPAA ratings, release dates, runtimes, genres, directors, writers, actors, brief plot summaries, languages, countries of origin, number of awards received/nominated, various user ratings on a scale from 1-10, and box office revenue. It's worth noting that *not all of the movies have data for box office revenue*, which is a key aspect of my analysis. This may be because the film is currently still in theaters or (like with the year 1976) there is no readily accessible documentation on the total revenue of the film. 

### Rationale
As someone interested in horror films, and someone who is somewhat familiar with the history of horror cinema, I felt that 2026 was a stand-out year for the genre. Some of the highest grossing films of this year came from the genre and the horror represented in these films seemed to be especially relatable for audience members. Initially, I had hoped that this project would allow me to explore how horror over the past 50 years has reflected fears that permeate in American culture, however since I was relying upon data for the years' top grossing films I ran into two issues: 1) besides 2026, most of the years had only 2-3 horror films represented, and 2) when sifting through scholarly works, namely Kendell R. Phillips' *Projected Fears: Horror Films and American Culture*, it was clear to me that the horror films that both left the biggest impacts on American culture and best reflected the fears of American culture were not the ones at the top of the box office. My project thus evolved into a more general exploration of cinema trends as a whole between 1976-2026. It has been interesting to see which genres have become more/less popular with audiences and funny to see what forgettable films made the Top 50 of these years. 

### Workflow
- Called the OMDb API with requests.get for each individual movie from the Top 50 Highest Grossing Films of 2026, 2016, 2006, 1996, 1986, and 1976 using Python.
  - Probable that a loop function may be used to call the API, though the API parameters make creating a loop a little complicated.
  - A note: the 2026 data was pulled forever ago! The box office has changed significantly over the past month.
- Exported gathered data to CSV files ("2026movies.csv", "2016movies.csv", etc...) and cleaned using OpenRefine.
  - Any film that had more than 1 genre originally was altered so there was only 1 main genre, whichever was the most present.
  - Any film from 1976 which had N/A for box office revenue was altered; box office data found from Wikipedia was inserted.
- Visualized gathered data using Pandas.
- Analysis to be presented in class.

### Further Uses
I hope to see an actual analysis along the lines of my original concept wherein someone might analyze horror movie box office trends and reflect on the dominating fears within American culture, but I would also be glad to see how data analysis of the highest grossing films might further evolve in general. Box office revenue provides fascinating data which when collected could add finer details to the larger history of cinema. In terms of areas of improvement, I took some liberties in collecting the domestic grossing data for 1976 as I could not find a concrete list of more than 10 films from that year. It would be wonderful to see an expansion of this project with an emphasis on more accurate data pulls from earlier eras of cinema. When cleaning my data with OpenRefine, I selected one main genre for each film (as some had as many as three or four different listed) to make the visualization cleaner. I also added genres that were not among those listed by the OMDb API for films that required an outside genre term, like 'Superhero' or 'Western'. I would be interested to see a different source utilized for this project of analyzing film data other than the OMDb API and compare aspects between the datasets. I am interested in how the NLTK library might be used to analyze the language of contemporaneous viewer reviews from these eras. Qualitative, not just quantitative, data is crucial in studying the trends of a human art form. With films, it's easy to identify what people like or don't like based off of what succeeds at the box office, but I find that there is an extra layer of substance when the "why" is revealed: why somebody likes this movie, why someone else hates it, this "why" is something that I would like to see recorded and analyzed. 

### Files
- **Clean CSVs Folder:** This folder contains the cleaned CSVs with data on the top 50 movies of 1976, 1986, 1996, 2006, 2016, and 2026. 
- **Visualized Charts Folder:** This folder contains some of the key charts that visualize the CSV data.
- **Workbooks with Pandas Folder:** This folder contains the workbooks where the visualized charts were created, and where I played around a bit with visualizing.
- **76to26movies.csv:** A large CSV file containing the raw/unclean film data from 1976-2026.
- **movie_data.ipynb:** The workbook containing the call requests from the OMDb API and early experiments with Pandas.
- **moviecharts.ipynb:** The workbook with key visualized Pandas charts (charts can be found in Visualized Charts Folder). 
- **README.md:** Where the details of this project can be found!
