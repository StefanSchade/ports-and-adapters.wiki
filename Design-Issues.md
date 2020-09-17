== Design questiongs

=== Persistence of Value Objects in DB

related resources:


* Stack Overflow Discussion[https://stackoverflow.com/questions/12771343/jpa-storing-collection-of-value-objects-composed-by-entity] with answers very much unaware of the problem
* http://thepaulrayner.com/persisting-value-objects/#:~:text=In%20the%20DDD%20sample%20app,approach%20for%201%2DMany%20relationships.[Paul Rayner: Persisting Value Objects]

The people answering on stack overflow where apparently unaware of the problem, but their intuitive answer seems to be legit, if I read the Blog post. So my solution is, to grant the object identity in the JPA representation and keep it as a pure value object in the domain.



