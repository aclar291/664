## American Cinema Trends from 1976 to 2026

### Description
Utilizing the OMDb API (the Open Movie Database API) and Box Office Mojo's Domestic Box Office calendar gross tables, I collected data from the top 50 films of 1976, 1986, 1996, 2006, 2016, and 2026 to assess what American audiences were most interested in watching over the past 50 years and speculate how that might reflect aspects of contemporaneous American culture. The dataset that I created contains: movie titles, year of release, MPAA ratings, release dates, runtimes, genres, directors, writers, actors, brief plot summaries, languages, countries of origin, number of awards received/nominated, various user ratings on a scale from 1-10, and box office revenue. It's worth noting that *not all of the movies have data for box office revenue*, which is a key aspect of my analysis. This may be because the film is currently still in theaters or (like with the year 1976) there is no readily accessible documentation on the total revenue of the film. 

### Rationale
As someone interested in horror films, and someone who is somewhat familiar with the history of horror cinema, I felt that 2026 was a stand-out year for the genre. Some of the highest grossing films of this year came from the genre and the horror represented in these films seemed to be especially relatable for audience members. Initially, I had hoped that this project would allow me to explore how horror over the past 50 years has reflected fears that permeate in American culture, however since I was relying upon data for the years' top grossing films I ran into two issues: 1) besides 2026, most of the years had only 2-3 horror films represented, and 2) when sifting through scholarly works, namely Kendell R. Phillips' *Projected Fears: Horror Films and American Culture*, it was clear to me that the horror films that both left the biggest impacts on American culture and best reflected the fears of American culture were not the ones at the top of the box office. My project thus evolved into a more general exploration of cinema trends as a whole between 1976-2026. It has been interesting to see which genres have become more/less popular with audiences and funny to see what forgettable films made the Top 50 of these years. 

### Workflow
- Called the OMDb API with requests.get for each individual movie from the Top 50 Highest Grossing Films of 2026, 2016, 2006, 1996, 1986, and 1976 using Python.
  - Probable that a loop function may be used to call the API, though the API parameters make creating a loop a little complicated.
- Exported gathered data to CSV files ("2026movies" and "movies") and visualized gathered data using Pandas.
- Sorted and cleaned CSV data using OpenRefine.
- Analyzed textual data (plot summaries) using NLTK.
- Analyzed the cleaned and visualized data.
- Findings to be presented in class.

### Further Uses
I hope to see an actual analysis along the lines of my original concept wherein someone analyzes horror movie box office trends and reflects on the dominating fears within American culture, but I would also be glad to see how data analysis of the highest grossing films might further evolve in general. Both box office revenue and contemporaneous viewer reviews provide fascinating data for a larger history of cinema. I am also interested to see how the NLTK text analysis might be used for larger plot summaries. For the purposes of this project, a single sentence summary was provided by the OMDb API. I would be interested to see how a researcher in the future might utilize the NLTK library to analyze larger paragraphs of plot. 

### Files
- moviedata.ipynb :
- 2026movies :
- movies :
- 2026movies.ipynb :
- allmovies.ipnyb :
- readme.md :
