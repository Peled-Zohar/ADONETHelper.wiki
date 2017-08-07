In order to work with **ADONETHelper** you need to initialize an instance that implements the IDBHelper interface.  
To do that, you need to use the static method called `GetInstance` in the static class called `DBHelperFactory`.  
This method receives two arguments. The first is a member of the `DataBaseType` enum, and then second is the connection string to the database.  
Since you will use this instance to handle all your database CRUD statements, it's best to keep it as a class level variable and initialize it only once, in the data access class constructor:

<!-- language: lang-cs -->  

    internal class DataAccess
    {
        private IDBHelper _DB;

        public DataAccess()
        {
            var connectionString = ConfigurationManager.ConnectionStrings["connectionString"].ConnectionString;
            _DB = DBHelperFactory.GetInstance(DataBaseType.SQLServer, connectionString);
        }

    // The rest of the data access code goes here.
    }
    
Once you have initialized the IDBHelper instance, you can use it for executing sql statements.  
For instance, fill a `DataSet` with the results of a query:

    internal DataSet GetPeople()
    {
        var sql = "SELECT Id, First_Name, Last_Name, Age FROM Persons";
        return _DB.FillDataSet(sql, CommandType.Text);
    }

Or update a table:

    internal void UpdateFirstName(int id, string firstName)
    {
        var parameters = new IDbDataParameter[]
        {
            _DB.CreateParameter("@First_Name", ADONETType.VarChar, firstName),
            _DB.CreateParameter("@Id", ADONETType.Int, id)
        };
        var sql = "UPDATE Persons SET First_Name = @First_Name WHERE Id = @Id";
        return _DB.ExecuteNonQuery(sql, CommandType.Text, parameters);
    }

You can also use stored procedures (with or without output parameters):

    internal Person GetPersonDetails(int id)
    {
        var person = new Person();
        var parameters = new IDbDataParameter[]
        {
            _DB.CreateOutputParameter("@Age", ADONETType.Int),
            _DB.CreateOutputParameter("@FirstName", ADONETType.NVarChar, 4000),
            _DB.CreateOutputParameter("@LastName", ADONETType.NVarChar, 4000),
            _DB.CreateParameter("@Id", ADONETType.Int, id)
        };
        _DB.ExecuteNonQuery("stp_GetPersonDetailsById", CommandType.StoredProcedure, parameters);
        person.Age = parameters.GetValueOrDefault<int>("@Age");
        person.FirstName = parameters.GetValueOrDefault<string>("@FirstName");
        person.LastName = parameters.GetValueOrDefault<string>("@LastName");
        return person;
    }