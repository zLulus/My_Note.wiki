Model是全局变量，一个页面一个

前台
@ModelWebApplication1.Models.Movie;
@{
    ViewBag.Title = "ModelTest";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
 
<h2>ModelTest</h2>
<label>@Model.ID</label>
<label>@Model.Name</label>
<label>@Model.Director</label>
后台
public ActionResult ModelTest()
{
    Movie movie=newMovie();
    movie.Director = "haha";
    movie.ID = "1";
    movie.Name = "山有虎2333";
    return View(movie);     //这样塞进去
}