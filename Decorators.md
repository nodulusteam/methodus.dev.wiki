Typescript decorators are really awesome! Methodus uses a mixture of class and method decorators to annotate the different parts of the application.

### Class decorators
- @MethodConfig

### Function/Method decorators
- @Method
- @MethodPipe

### Arguments decorators
- @Param
- @Body
- @Query
- @Files
- @Headers
- @Response
- @Request
- @SecurityContext

 <table>
 <tr><td>Decorator</td><td>Verb</td><td>Description</td></tr>
  <tr><td>@Body()</td><td>Post</td>same as body in express, a name can be passed to get a specific key within the body object<td></td></tr>
   <tr><td>@Query()</td><td>All</td><td>All	same as query in express, a name can be passed to get a specific key within the query object</td></tr>
     <tr><td>@Param()</td>
     <td>All</td>
     <td>All	same as param in express, a name can be passed to get a specific key within the param object.</td></tr>
 <tr><td>@File()</td><td>Post</td><td>same as files in express + multer , a name can be passed to get a specific key within the body object	 </td></tr>
 
  
   
   <tr><td>Special Mappings</td><td></td><td></td></tr>
    <tr><td>@Response()</td><td>All</td><td>same as res in express, the mapping should be used when we need to pipe a stream to the response</td></tr>
     <tr><td>@Request()</td><td>All</td><td>	same as req in express, the mapping should be used when we need to pipe a stream to the request	</td></tr>    
 </table> 
