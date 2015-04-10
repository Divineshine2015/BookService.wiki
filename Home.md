``Welcome to the BookService wiki!

###Intro to WebApI

1. what is the difference in routing? This application should route to Azure for hosting.
2. Which Region did I select for hosting application? East US
3. http://bookservice9112.azurewebsites.net/ 

###Part 2:
Controllers and Models-
`1. Names of my controllers methods are "BooksController and AuthorsController"`
`2. 2 tables will be added`
`3.Model types: Author and Book ; Stored Values:ID, Name and id, title,year,price,AuthorId,Genre, and Author.`

###Part 3:
1. The "Configuration.cs" class (in the Migrations folder) handles the seeding of the database.
2. In the Package Manager Console, calling the seed method; "add -Migration (name)" method.
3. by using the addOrUpdate function when adding new records.

###Part 4:
1.put breakpoint within Get: Api/Books method and expand to view results and refresh the show database selected items.
2.GetBooks()- methods in the bookcontroller.
3.AuthorId column and ID
4. By using a virtual Author of object Author and AuthorId property in the model, EF identifies the foreign key. 
5. At Runtime, circular References is missing a break in collection from database.

###Part 5:
1. "Select" statement selects fields within a table to reference, like a pointer.
2. "Reference() methods points to storage location for reference to where navigation.
3. "include() method query and creates/set a source and path to data to include.

###Part 6:
1."Install Package" installs a package into Visual Studio.
2. Knockout.js is a JavaScript library to reference a pre-coded scripts to render on the frondend or browser side and handles data binding.
3.view model is the ko-script gathering the data and to bind to view.

###Part 7:
<ul>
<li>1. Data-bind attribute makes the binding values happen.</li>
<li>2. "ul" element creates a list and "li" tag list the items on the list.</li>
<li>3.On the App.js  we set the URL to 'api/books page and and call the GetBooks() to load BookDTO data.</li>
</ul>
###Part 8:
1.ko.applyBindings() function my view model data and getBookDetail() manage the details.
2. Within my view html, the details hyperlink is calls a OnClick() that acts as a switch to enable display.
3.When href link is clicked it runs the getBookDetail() to gather data; and the Details table is loaded from returning js veiwmodel() with self.details dataset object included or loaded.

###Part 9:
1. knockout is binding is getting each value using the "data-bind" attribute on the input fields.
2. when the select button is clicked newBook() method is called and sets the property value and gets the authorId and adds the record.
3. Post is the HTTP verb used to the server to add book.