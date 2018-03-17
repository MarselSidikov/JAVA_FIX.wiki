# JSP

* JavaServerPages - технология, позволяющая разработчикам на Java избежать вывода содержимого страницы посредством использования PrintWriter непосредственно в сервлете. Вместо этого разработчик создает файл с расширением .jsp, который может содержать HTML/JS/CSS/JAVA/JSTL-код. Данный файл компилируется Jasper 2 JSP Engine в класс-сервлет, который уже выводит соответствующую информацию через PrintWriter.

[Jasper](https://tomcat.apache.org/tomcat-7.0-doc/jasper-howto.html)

* Использование JSP упрощает взаимодействие между frontend- и backend-разработчиками, так как разработка компонентов, отвечающих за представление ведется в отдельных файлах, минимально связанных с основным кодом сервера.


* Поскольку код JSP компилируется в обычный java-класс, внутри JSP допустимо испольование java-кода (скриплеты). 

## Передача информации на JSP-страницу

Если данные с сервлета были включены в атрибуты запроса, например так:

```JAVA
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        List<User> users = usersRepository.findAll();
        request.setAttribute("usersFromServer", users);
        RequestDispatcher dispatcher = request.getServletContext().getRequestDispatcher("/jsp/signUp.jsp");
        dispatcher.forward(request, response);
    }
```

то на JSP странице атрибут usersFromServer можно получить следующим образом:

```JSP
<%
    ArrayList<User> users =
            (ArrayList) request.getAttribute("usersFromServer");

%>
<table>
    <tr>
        <th>User name</th>
        <th>Birth Date</th>
    </tr>
    <% for (User user : users) {
    %>
    <tr>
        <td><%=user.getName()%>
        </td>
        <td><%=user.getBirthDate()%>
        </td>
    </tr>
    <%}%>
</table>
```

Можно заметить, что внутри JSP-файла имеется возможность получить объект запроса request путем добавления java-кода внутри тегов <% %>.

Вывод значения на страницу можно сделать с помощью выражения <%=объект.методДоступа()%>.

## JSP как сервлет

При запуске war-файла через IntelliJIDEA можно в логах IDE увидеть путь, где располагаются скомпилированные классы-сервлеты, например:

```
Using CATALINA_BASE:   "C:\Users\admin.WIN-IPM3OA3VQNQ\.IntelliJIdea2017.2\system\tomcat\Unnamed_4__JspExamples_3"
```

Полный путь к скомпилированному в java JSP-файлу signUp.jsp (данный файл появится после первого обращения в браузере):

```
file:///C:/Users/admin.WIN-IPM3OA3VQNQ/.IntelliJIdea2017.2/system/tomcat/Unnamed_4__JspExamples_3/work/Catalina/localhost/ROOT/org/apache/jsp/jsp/signUp_jsp.java
```

Объявление файла:

```JAVA
public final class signUp_jsp extends org.apache.jasper.runtime.HttpJspBase
    implements org.apache.jasper.runtime.JspSourceDependent,
                 org.apache.jasper.runtime.JspSourceImports {
   	...
}
```

* Заметим, что класс signUp_jsp является потомком класса HttpJspBase, который в свою очередь является потомком класса HttpServlet.

Вывод информации в классе signUp_jsp:

```JAVA
out.write("\r\n");
      out.write("\r\n");
      out.write("\r\n");
      out.write("<html>\r\n");
      out.write("<head>\r\n");
      out.write("    <title>Title</title>\r\n");
      out.write("</head>\r\n");
      out.write("<body>\r\n");

    ArrayList<User> users =
            (ArrayList) request.getAttribute("usersFromServer");


      out.write("\r\n");
      out.write("<table>\r\n");
      out.write("    <tr>\r\n");
      out.write("        <th>User name</th>\r\n");
      out.write("        <th>Birth Date</th>\r\n");
      out.write("    </tr>\r\n");
      out.write("    ");
 for (User user : users) {
    
      out.write("\r\n");
      out.write("    <tr>\r\n");
      out.write("        <td>");
      out.print(user.getName());
      out.write("\r\n");
      out.write("        </td>\r\n");
      out.write("        <td>");
      out.print(user.getBirthDate());
      out.write("\r\n");
      out.write("        </td>\r\n");
      out.write("    </tr>\r\n");
      out.write("    ");
}
      out.write("\r\n");
      out.write("</table>\r\n");
      out.write("</body>\r\n");
      out.write("</html>\r\n");
```

Заметим, что часть HTML-кода исходной страницы выводятся через знакомый нам метод out.write, а скриплеты JSP (java-вставки) просто определены внутри скомпилированного java-кода.


## JSTL

* JavaServer Pages Standard Tag Library - расширение спецификации JSP, позволяющее использовать особые выражения - теги, для того, чтобы упростить понимание JSP-кода разработчиками представления и уменьшить количество стороннего java-кода на исходной странице.

[Интересные примеры](https://www.tutorialspoint.com/jsp/jsp_standard_tag_library.htm)

[Реализация своих тегов](https://www.tutorialspoint.com/jsp/jsp_custom_tags.htm)

Благодаря использованию JSTL, получение и вывод информации из запрос выглядит более дружелюбно:

```JSP
<%@ taglib uri = "http://java.sun.com/jsp/jstl/core" prefix = "c" %>
<html>
<head></head>
<body>
<table>
        <tr>
            <th>User name</th>
            <th>Birth Date</th>
        </tr>
        <c:forEach items="${usersFromServer}" var="user">
            <tr>
                <td>${user.name}</td>
                <td>${user.birthDate}</td>
            </tr>
        </c:forEach>
    </table>
<body>
<html>
```

Следует обратить внимание на необходимость указания префикса "c" для обеспечения доступа к тегам. Также для подключения библиотеки тегов требуется указать соответствующую зависимость в pom.xml

## Получение Cookie внутри JSP-страницы

Для получения Cookies внутри страницы следует использовать выражение вида:

```
${cookie.cookieName.value}
```

где вместо cookieName указывается название необходимой cookie. 