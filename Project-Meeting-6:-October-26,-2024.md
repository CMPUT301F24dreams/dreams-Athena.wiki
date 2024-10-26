What we spoke about in today's meeting:
# **Project Structure and Functionalities **

**Folder Cleanup**
- Database connections and controllers should be merged, they handle the same thing.
- Classes and their respective controllers/observers should be separated. (Controllers change the database, observers changes the view)
- Classes should notify the observer that it's structure has changed, as well as notifying controllers to change the database.

**Database**
- As of now, how we handle input validity is up to the person who codes the functionality. We can change this later.

**Waitlist**
- Event Controller will handle the waitlists. (Each event should handle it's own waitlist)

**Roles**
- Users will be a superclass of entrant, admin and organizer, holding common fields such as name, phone-number, or whatever else.

# **Progress Updates**

**Ahmed and Eric**:
- They have implemented profiles I believe, correct me if I am incorrect.

**Roger**
- I will be working on the handling of events today, as well as their tests.

**David**
- Has done most of the code regarding sampling

**Daman** 
- He's busy this weekend, but will work on more database functionality on monday, such as document creation, updating, etc.