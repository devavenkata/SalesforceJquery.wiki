Salesforce Integration with Jquery
----------------------------------------------
We need to craete a new VF page and integrate Jquery Library in 2 ways:

1. Use as below
   <apex:page>
      <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"/>  
      <script>
$(document).ready(function(){
   console.log('---First --');  
});

      </script>
   </apex:page>

2. Download Jquery Library and create a Static resource and use as below

   <apex:page >
     <apex:includeScript value="{!$Resource.JqueryLibrary}"/>
     <script>
      $(document).ready(function(){
       console.log('---First --');
      });
      $(window).ready(function(){
       console.log('---Second--');  
      });

     function MyJqueryJS()
     {
      console.log('---Am Here--');    
     }
    </script>
    <div id="jquerytest"> This is for Jqyery </div>
    <input type="button" value="Click Me" name="button" onClick="MyJqueryJS()" />
  </apex:page>



