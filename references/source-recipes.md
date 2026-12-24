# Source recipes

Search addresses and tricks learned while building the tree. They save an allowance, and they let you hand a person one exact link when they are your eyes. They were true when written, so if one fails, note it and move on. Several of these need a real browser.

## FamilySearch (free account needed)

- Search by address, which is surer than the form:
  `https://www.familysearch.org/en/search/record/results?q.givenName=John&q.surname=Creedon&q.birthLikePlace=Massachusetts&q.birthLikeDate.from=1890&q.birthLikeDate.to=1894`
- Other parts to add: `q.fatherGivenName`, `q.fatherSurname`, `q.motherGivenName`, `q.motherSurname`, `q.spouseGivenName`, `q.spouseSurname`, `q.residencePlace`, `q.residenceDate.from` and `.to`, `q.deathLikePlace`, `q.deathLikeDate.from` and `.to`, `q.marriageLikePlace`, `q.marriageLikeDate.from` and `.to`, `q.anyPlace`. Add `q.surname.exact=on` for exact spelling, and `f.collectionId=<number>` to stay in one collection.
- A record page looks like `https://www.familysearch.org/ark:/61903/1:1:XXXX` and usually links to the image. Cite that address with the collection, film and image number.
- Registers with no index are browsed from the Catalog, `https://www.familysearch.org/en/search/catalog`, by place. A key icon means the film opens only at one of their centres.
- Some handwritten collections can be searched by their full text at `https://www.familysearch.org/en/search/full-text`.

## Census and other film on archive.org

- Search archive.org for the census year, state and county, or for "soundex 1920 New York". Population schedules 1790 to 1930 and the 1880, 1900 and 1920 name indexes are there.
- One page: `https://archive.org/download/<item-id>/page/n<number>_w1600.jpg`
- An enlarged piece, as percentages of the page: `https://iiif.archive.org/iiif/<item-id>$<number>/pct:x,y,w,h/1270,/0/default.jpg`
- The full text of a book: `https://archive.org/stream/<item-id>/<item-id>_djvu.txt`
- The name indexes are filed by Soundex code, which is the first letter and three digits for the consonants that follow. Leader L360, Creedon C635, Gross G620, Genthner G536, Cooke C200, Singleton S524, Morse M620, Miller M460, Dugan D250, Ahern A650, Whalen W450, Brown B650, Manso M520, Alvarez A416.

## Later United States censuses

- 1950, by name: `https://1950census.archives.gov/search/?state=NY&county=Dutchess&name=Miller`. Independent cities count as their own county.
- 1940: `https://1940census.archives.gov`, by enumeration district once you know a street.

## State indexes

- **Maine.** `https://www.mainegenealogy.net/` has marriages 1892 to 1966 and deaths from 1955. Its result pages open directly, for example `death_search_results.aspx?firstname=&lastname=Leader&spelling=exact`.
- **Massachusetts.** The state archives index of births, marriages and deaths 1841 to 1910 gives name, town, year, volume and page, but no parents: `https://www.sec.state.ma.us/vitalrecordssearch/VitalRecordsSearch.aspx`
- **New York.** Deaths outside New York City from 1957: `https://health.data.ny.gov/resource/vafa-pf2s.json`. Earlier state indexes are page images on archive.org, alphabetical within each year.
- **Connecticut.** `https://www.connecticutgenealogy.org/` gives names, dates and towns for marriages and deaths from 1897.

## Newspapers

- **Old Fulton NY Post Cards,** `https://fultonhistory.com/Fulton.html`, is the best free source for New York. It is slow and needs a real browser. Put exact phrases in quotes, and use `Dugan w/15 "Arlington avenue"` for words near each other. It gives no page address, so cite the file name and a phrase that finds it again.
- **NYS Historic Newspapers,** `https://nyshistoricnewspapers.org`, and **HRVH,** `https://news.hrvh.org`, for the Hudson valley.
- **Google News Archive** has Lewiston, Maine. `https://news.google.com/newspapers?nid=<nid>&dat=YYYYMMDD&printsec=frontpage`, with nid `oQQVFBP0nzwC` for the Lewiston Evening Journal and `IT5EXw6i2GUC` for the Lewiston Daily Sun.
- **Chronicling America,** at the Library of Congress, for the rest of the country.

## England, Ireland and Spain

- FreeBMD, `https://www.freebmd.org.uk`. Births from late 1911 show the mother's maiden name, which finds brothers and sisters.
- Lancashire Online Parish Clerks, `https://www.lan-opc.org.uk`. Marriages give fathers' names and work.
- Irish civil and church records, `https://www.irishgenealogy.ie`. Catholic registers as page images, `https://registers.nli.ie`.
- PARES, `https://pares.cultura.gob.es`, including its migration portal.
- Steve Morse's one-step pages, `https://stevemorse.org`, search the ship lists better than the ship sites do.

End of source-recipes.md
