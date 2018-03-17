# JSP

* JavaServerPages - технология, позволяющая разработчикам на Java избежать вывода содержимого страницы посредством использования PrintWriter непосредственно в сервлете. Вместо этого разработчик создает файл с расширением .jsp, который может содержать HTML/JS/CSS/JAVA/JSTL-код. Данный файл компилируется Jasper 2 JSP Engine в класс-сервлет, который уже выводит соответствующую информацию через PrintWriter.

[Jasper](https://tomcat.apache.org/tomcat-7.0-doc/jasper-howto.html)

* Использование JSP упрощает взаимодействие между frontend- и backend-разработчиками, так как разработка компонентов, отвечающих за представление ведется в отдельных файлах, минимально связанных с основным кодом сервера.


* Поскольку код JSP компилируется в обычный java-класс, внутри JSP допустимо испольование java-кода. 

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