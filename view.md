### html-navigation.json 
Is a file that maps the url to the actual path of html files. 
## {
     "/url/to/file" : "view/path/to/file.html"
## }

It is better to use it in both server and view to map the urls to the files. It makes creating the Demo easier, if you know what i mean :8ball: 

the class dreamteam.battleship.service.navigator.HtmlNavigator is responsible to map the files. 

    <servlet>
        <servlet-name>html-navigator</servlet-name>
        <servlet-class>dreamteam.battleship.service.navigator.HtmlNavigator</servlet-class>
        <init-param>
            <param-name>navigationFile</param-name>
            <param-value>/WEB-INF/html-navigation.json</param-value>
        </init-param>
    </servlet>

    <servlet-mapping>
        <servlet-name>html-navigator</servlet-name>
        <url-pattern>/html/*</url-pattern>
    </servlet-mapping>

   to call a service you must call the url /service/[service-name]
### AND
   to call a html file you must call the url /html/[name-of-the-file-in-the-html-navigation.json]