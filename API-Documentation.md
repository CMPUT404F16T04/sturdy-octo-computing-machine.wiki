### Node interconnection:  
Adding a Node via admin panel, create user for that node object but you can leave the "approve" that user account to false, basic-auth still works with unapproved accounts. Deleting the node will delete the associated user too.  
Node will also store a textual form of the id and password to connect and gain access to the foreign node.

### Pagination and Size For Posts & Comments
For posts and comments in the GET URL one can also provide page and size.  
If a page is provided, it returns the results for that page, if no page is provided it returns page 0.    
If a size is provided, it returns pages in this size up to the maximum set on the server. If no size is provided it returns the default page size.  

**Examples:**  
- `GET http://cmput404f16t04dev.herokuapp.com/api/author/posts?page=4&size=50`  
- `GET http://cmput404f16t04dev.herokuapp.com/api/author/posts?page=4`  
- `GET http://cmput404f16t04dev.herokuapp.com/api/author/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments?page=4&size=50`  
- `GET http://cmput404f16t04dev.herokuapp.com/api/author/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments?page=4`  

### Posts Related  
[Single Post Access: **GET /api/posts/{post_id}**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Single-Post-Access)  
[Public Posts Access: **GET /api/posts/**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Public-Posts-Access)  
[Author Visible Posts Access: **GET /api/author/posts/**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Author-Visible-Posts-Access)  
[Posts by Author Access: **GET /api/author/{AUTHOR_ID}/posts/**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Posts-by-Author-Access)  
[Comments Access: **GET /api/posts/{POST_ID}/comments**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Comments-Access)  
[Image Access: **GET /api/images/{IMAGE_ID}/**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Image-Access)  

### Author Related  
[Author's Profile Access: **GET /api/author/{AUTHOR_ID}**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Author's-Profile)  

### Friend Related
[Friends List Access: **GET /api/friends/{authorid}**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Friends-List-Access)  
[Check Friendship Access: **GET /api/friends/{authorid1}/{authorid2}**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Check-Friendship-Access)  
[Check List Friendship Access: **POST /api/friends/{authorid}**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Check-List-Friendship-Access)  
[Friend Request Access: **POST /api/friendrequest**](https://github.com/CMPUT404F16T04/sturdy-octo-computing-machine/wiki/API-Doc:-Friend-Request-Access)  

## Service/Host Name
Note that all of the above endpoints are appended to the host name of the server. EG: When running locally, they would (probably) be appended to '127.0.0.1:8000', such as '127.0.0.1:8000/api/posts'. At the time of writing, the application is available at 'http://cmput404f16t04dev.herokuapp.com' as well.

