using MySql.Data.MySqlClient;
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
MySqlConnectionStringBuilder connstring =new();
connstring.Server = "localhost";
connstring.Database = "v3";
connstring.Password = "root";
connstring.UserID = "root";

MySqlConnection conn = new(connstring.ConnectionString);
conn.Open();
app.MapGet("/notes", () =>
{
string sql = "";

try
{
    var items = new List<object>();
    MySqlCommand command = new(sql, conn);
    MySqlDataReader reader = command.ExecuteReader();
    while (reader.Read())
    {
        items.Add(new{
            id = reader.GetString(0),
            title_user = reader.GetString(1) + " - "+ reader.GetString(2),
            content = reader.GetString(3),
            formatted_date = reader.GetString(4).Replace(" ",".")
        });
    }
        return Results.Ok(items);
    }
    catch {
        return Results.StatusCode(500);
    }
});
app.Run();
/*
 pm.test("тут текст названия ответа", functoin () {
        pm.response.to.have.status(тут код статуса[200,500]);

        pm.exept(pm.response.headers.get("Content-type")).to.include("application/json");
});
 */
