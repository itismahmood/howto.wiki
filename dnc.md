ef:
         dotnet ef migrations add InitialCreate
         dotnet ef migrations list
         dotnet ef migrations script

         dotnet ef database update
         dotnet ef database drop

         ef dbcontext info
         ef dbcontext list
         ef dbcontext scaffold