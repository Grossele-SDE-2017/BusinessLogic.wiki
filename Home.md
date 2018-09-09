# BusinessLogic Service Wiki!
This service performs the business logic of the KnowYourTown application

## User

    `int addPerson( Person person);`

Creates a new person with the data passed by parameter
    
     `int updatePerson(Person person);`

Updates the specified person passed by parameter
    
     `int deletePerson( int idPerson);`

Deletes the person identified by the IdPerson
    
## PLace
    

     `int createPlace(int idPerson, Place place);`

Creates a place for the person specified with the parameters data

     `int updatePlace(int idPerson, Place place);`
    
Updates the place informations
    
     `int deletePlace(int idPlace);`
      
Deletes the place with idPlace specified
    
 ## Suggestion
    

     `List<Suggestion> getSuggestions(int idPerson);`

Returns a list of all the suggestions of that person
    

     `int addSuggestion(int idPerson, String title);`

Creates a new suggestion to the specified user with the title passed by parameter.

   
     `int updateSuggestion(int idPerson, Suggestion suggestion, String oldTitle);`
    
Updates the suggestion with title equal to oldTitle with the new data passed
  
     `int deleteSuggestion(int idSuggestion);`
    
Deletes the suggestion with the specified idSuggestion
    
    `int deleteSuggestionByTitle(int idPerson,  String title);`

Deletes the suggestion for the specified person with the title passe by parameter