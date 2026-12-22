ЗАДАНИЕ 4
public partial class MainWindow : Window
    {
        private string connectionString = "server=localhost;uid=root;pwd=root;database=pr4.1;";
        private string login;
        private string password;
        private bool check = false;
        private int checkAttempt = 0;

        public MainWindow()
        {
            InitializeComponent();
            int i = new Random(3).Next();
            ib1.Angle += 90;
            ib2.Angle += 90;
            ib3.Angle += 90;
            ib4.Angle += 90;
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
            login = LTB.Text;
            password = PTB.Text;
            if (!(login == null || password == null || login == "" || password == ""))
            {

                var conn = new MySqlConnection(connectionString);
                conn.Open();
                string sql = $"Select UserStatus, Blocked FROM Users WHERE Login = \"{login}\" and Password = \"{password}\"";
                var command = new MySqlCommand(sql, conn);
                var reader = command.ExecuteReader();
                if (reader.Read())
                {
                    bool UserStatus = reader.GetBoolean(0);
                    bool Blocked = reader.GetBoolean(1);
                    if (Blocked)
                    {
                        MessageBox.Show("Ваш аккаунт заблокирован, обратитесь к адиминистратору");
                        return;
                    }
                    if (!check)
                    {
                        checkAttempt++;
                        MessageBox.Show("Капча не пройдена");
                        if (checkAttempt == 3)
                        {
                            MessageBox.Show("Капча не пройдена 3 раза вы заблокированы, обратитесь к администратору");
                            reader.Close();

                            command = new MySqlCommand($"Update Users Set Blocked = true WHERE login = \"{login}\"", conn);
                            command.ExecuteNonQuery();
                        }
                        return;
                    }
                    MessageBox.Show("Вы успешно авторизовались");
                    Window1 v = new Window1(UserStatus);
                    conn.Close();
                    v.Show();
                    this.Hide();
                }
                else
                {
                    MessageBox.Show("Логин или пароль не верны");
                }
            }
            else {
                MessageBox.Show("Поля логин или пароль не заполнены");
            }
        }

        private void Button_Click_1(object sender, RoutedEventArgs e)
        {
            ib1.Angle += 90;
            ib2.Angle += 90;
            ib3.Angle += 90;
            ib4.Angle += 90;
            if (ib1.Angle == 450)
            {
                ib1.Angle = 90;
            }
            if (ib1.Angle == 360|| ib1.Angle == 0)
            {
                check = true;
            }
            else
            {
                check = false;
            }
        }
    }

---------------------------------------------------------------------------
public partial class Window1 : Window
    {
        public bool isadmin;
        public string connstring = "server=localhost;uid=root;pwd=root;database=pr4.1;";

        private MySqlDataAdapter _adapter;
        private DataTable _table;
        private MySqlConnection _connection;
        public Window1(bool admin)
        {
            InitializeComponent();
            isadmin = admin;
            loadUser();
        }
        public void loadUser()
        {
            if (isadmin)
            {
                buttonTable.Visibility = Visibility.Visible;
                insertBut.Visibility = Visibility.Visible;
                saveBut.Visibility = Visibility.Visible;
            }

            string sql = "SELECT * FROM users WHERE UserStatus = false";

            _connection = new MySqlConnection(connstring);
            _connection.Open();

            _adapter = new MySqlDataAdapter(sql, _connection);

            var builder = new MySqlCommandBuilder(_adapter);

            _table = new DataTable();
            _adapter.Fill(_table);

            usersgrid.ItemsSource = _table.DefaultView;

        }


        private void buttonTable_Click(object sender, RoutedEventArgs e)
        {
            usersgrid.Visibility = Visibility.Visible;
        }

        private void insertBut_Click(object sender, RoutedEventArgs e)
        {
            if (_table == null)
            {
                MessageBox.Show("Таблица не загружена.");
                return;
            }

            _table.Rows.Add(_table.NewRow());

            usersgrid.ScrollIntoView(usersgrid.Items[usersgrid.Items.Count - 1]);

        }

        private void saveBut_Click(object sender, RoutedEventArgs e)
        {
            usersgrid.CommitEdit(DataGridEditingUnit.Cell, true);
            usersgrid.CommitEdit(DataGridEditingUnit.Row, true);

            try
            {
                int changed = _adapter.Update(_table);
                MessageBox.Show($"Сохранено строк: {changed}");
                loadUser(); 
            }
            catch (Exception ex)
            {
                MessageBox.Show("Ошибка сохранения: " + ex.Message);
            }
        }
    }

-------------------------------------------------------------
ЗАДАНИЕ 5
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
----------------------------------------------------
POSTMAN
/*
 pm.test("тут текст названия ответа", functoin () {
        pm.response.to.have.status(тут код статуса[200,500]);

        pm.exept(pm.response.headers.get("Content-type")).to.include("application/json");
});
 */
------------------------------------------------------
ЗАДАНИЕ 6
Метод возвращает список всех заметок (записей из таблицы notes) с информацией об авторе. Данные извлекаются из базы данных MySQL z5 с помощью запроса, который объединяет таблицы notes и users по полю Users_idUsers = idUsers.
