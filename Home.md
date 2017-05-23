Welcome to the TinyPass wiki!

Tiny Pass 是一個極輕量化的 DTO (Data Transfer Object) 擴允程式 , 目標為自動轉換 DataReader/DataTable 為指定物件.

如下列範例 👍 
<code>
  SqlCommand cmd = new SqlCommand("select * from Categories", Connection);
  var Categories = TinyPass<CategoriesEntry>.QueryAll(cmd.ExecuteReader()); 
  foreach(var Categorie in Categories)
  {
    Debug.Print($"{Categorie}"); 
  }
  class CategoriesEntry
  {
     public int CategoryID { get; set; }
     public string CategoryName { get; set; }
     public string Description { get; set; }
     public byte[] Picture { get; set; }
     public override string ToString()
     {
       return $"CategoriesEntry (CategoryID={CategoryID} CategoryName='{CategoryName}'  Description='{Description}'  Picture Size={Picture?.Length}";
     }
}
</code>
輸出結果

CategoriesEntry (CategoryID=1 CategoryName='Beverages'  Description='Soft drinks, coffees, teas, beers, and ales'  Picture Size=10746
CategoriesEntry (CategoryID=2 CategoryName='Condiments'  Description='Sweet and savory sauces, relishes, spreads, and seasonings'  Picture Size=10746
CategoriesEntry (CategoryID=3 CategoryName='Confections'  Description='Desserts, candies, and sweet breads'  Picture Size=10746
CategoriesEntry (CategoryID=4 CategoryName='Dairy Products'  Description='Cheeses'  Picture Size=10746
CategoriesEntry (CategoryID=5 CategoryName='Grains/Cereals'  Description='Breads, crackers, pasta, and cereal'  Picture Size=10746
CategoriesEntry (CategoryID=6 CategoryName='Meat/Poultry'  Description='Prepared meats'  Picture Size=10746
CategoriesEntry (CategoryID=7 CategoryName='Produce'  Description='Dried fruit and bean curd'  Picture Size=10746
CategoriesEntry (CategoryID=8 CategoryName='Seafood'  Description='Seaweed and fish'  Picture Size=10746
