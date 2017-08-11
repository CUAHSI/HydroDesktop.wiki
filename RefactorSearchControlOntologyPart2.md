In this step we are refactoring the ontology methods into a new class:

* Create a new class, HdSearchOntologyRefinement.cs ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_01_NewClass.JPG?raw=true)
* copy over the ontology method from the SearchControl.cs to the new 
* I am using JetBrains Resharper, so I add the using fo using resharper ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_02_Resharper_handleMissingUsings.JPG?raw=true)
* I note that one line appears to have an error ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_03_errorInGetOntologyMethod.JPG?raw=true)
	* the GetOntologyFilePath()  has a dependency on the ontology file name.
* We will remove the dependency using a setting (so that the file can be renamed in the future)
	* open SearchControl.cs, find _ontologyFilename. ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_04_fixed%20setting.JPG?raw=true)
	* It already is a setting, so just comment out, and move to the HdSearchOntologyRefinement.cs 
* Note that when I comment it out, another line goes red. ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_05_dependentOntologyFilename.JPG?raw=true)
```sh
             {
                //txtFilename.Text = filename;
                treeviewOntology.Nodes.Clear();
                XmlDocument tmpxmldoc = new XmlDocument();
				tmpxmldoc.Load ( Application.StartupPath + "\\" + _ontologyFilename );
                FillTree(tmpxmldoc.DocumentElement, treeviewOntology.Nodes);
            }
```
* note that in the code there are two places where the same file is read into an xml document. 
* We found a location where a fixed filename is used.
```sh
tmpsyndoc.Load(Application.StartupPath + "\\Synonyms.xml");
```
* And, we have found another candiate for refactoring. We might consider moving these into the HdSearchOntologyRefinement.cs
```sh
private void FillTree(XmlNode node, TreeNodeCollection parentnode)
```
* Let's add a new setting, and for now, a static variable 
	* open settings.settings (in your projects, you might have to open the project properties, and add a settings file) ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_06_settings_synonyms.JPG?raw=true)
	* Add a private variable
```sh
private static readonly string _ontologySynonymsFilename = Properties.Settings.Default.synonymsFilename;
```
	* Modify the code, and make it correct to use the Path.Combine which will make it platform independent.
```sh
tmpsyndoc.Load(Path.Combine(Application.StartupPath, _ontologySynonymsFilename));
```
* Determine if AddNodeToTree is candidate for refactoring
	* FindUSages on  AddNodeToTree is used ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_07_findUsageforAddtreeNode.JPG?raw=true)
	* It goes directly to the method, so there is one usage. If there are multiple usages, it will show a list ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_08_usageforAddTreeNote.JPG?raw=true)
		* We look at the method that this calls CreateTreeNodeFromXmlNode(XmlNode node)![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_09_CreateTreeNode.JPG?raw=true)
			* it modifies the UI. so this is not a good case for refactoing.
* But, we should refactor this so that the file(s) are read by only one class
```sh
   public  class HdSearchOntologyHelper
    {
        private static readonly string _ontologyFilename = Properties.Settings.Default.ontologyFilename;
        private static readonly string _ontologySynonymsFilename = Properties.Settings.Default.synonymsFilename;

		public  static XmlDocument ReadOntologyXmlFile()
       {
           
       }
       public  static XmlDocument ReadOntologyXmlFile(string filename)
       {

       }
       public  static XmlDocument ReadOntologySymbologyXmlFile()
       {

       }
       public  static XmlDocument ReadOntologySymbologyXmlFile(string fileanme)
       {

       }
       public  static XmlDocument ReadXmlFile(string fileanme)
       {

       }
```

Fill the methods in
```sh
 public static XmlDocument ReadOntologyXmlFile()
       {
           return ReadXmlFile(_ontologyFilename);
       }
       public static XmlDocument ReadOntologyXmlFile(string filename)
       {
           return ReadXmlFile(filename);
       }
       public static XmlDocument ReadOntologySymbologyXmlFile()
       {
           return ReadXmlFile(_ontologySynonymsFilename);
       }
       public static XmlDocument ReadOntologySymbologyXmlFile(string filename)
       {
           return ReadXmlFile(filename);
       }
       private static XmlDocument ReadXmlFile(string filename)
       {
           XmlDocument tmpxmldoc = new XmlDocument();
           tmpxmldoc.Load(Path.Combine(Application.StartupPath, filename));
           return tmpxmldoc;
       }
```

Now refactor in SearchControl.cs

```sh
 private void button10_Click(object sender, EventArgs e)
        {
            try
            {
                //txtFilename.Text = filename;
                treeviewOntology.Nodes.Clear();
                //XmlDocument tmpxmldoc = new XmlDocument();
                //tmpxmldoc.Load ( Path.Combine(Application.StartupPath,_ontologyFilename ));
                var tmpxmldoc = HdSearchOntologyHelper.ReadOntologyXmlFile();
                FillTree(tmpxmldoc.DocumentElement, treeviewOntology.Nodes);
            }
            catch (Exception ex)
            {
                tboTypeKeyword.Text = ex.Message;
            }
            //adding synonyms to listbox1
           // XmlDocument tmpsyndoc = new XmlDocument();
            //tmpsyndoc.Load(Path.Combine(Application.StartupPath, _ontologySynonymsFilename));
            var tmpsyndoc = HdSearchOntologyHelper.ReadOntologySymbologyXmlFile();
            XmlNodeList nList = tmpsyndoc.GetElementsByTagName("SearchableKeyword");
            foreach (XmlNode nod in nList)
            {
                XmlElement elem = (XmlElement)nod;
                if (lbKeywords.Items.Contains(elem.InnerText) == false)
                {
                    lbKeywords.Items.Add(elem.InnerText);
                }
            }
        }
```
Wait, discover that Smboology.xml is read from a different location:
```sh
 private void listBox1_MouseUp(object sender, MouseEventArgs e)
        {
            tboTypeKeyword.Text = "";
            int keyIndex = lbKeywords.IndexFromPoint(e.Location);
            string strNode = lbKeywords.Items[keyIndex](keyIndex).ToString();
            //check for synonym
            //XmlDocument doc = new XmlDocument();
            //doc.Load(Application.StartupPath + "\\Synonyms.xml");
            var doc = HdSearchOntologyHelper.ReadOntologySymbologyXmlFile();

            XmlNodeList nList = doc.GetElementsByTagName("SearchableKeyword");

            foreach (XmlNode node in nList)
            {
                if (node.InnerText.ToLower() == strNode.ToLower())
                {
                    tboTypeKeyword.Text = node.NextSibling.InnerText;
                    FindInTreeView(treeviewOntology.Nodes, tboTypeKeyword.Text);
                }
            }
            //check ends
            if (tboTypeKeyword.Text == "")
            {
                tboTypeKeyword.Text = lbKeywords.Items[keyIndex](keyIndex).ToString();
                FindInTreeView(treeviewOntology.Nodes, tboTypeKeyword.Text);
            }
        }
```

And finnaly the orginal location:
```sh
       //Run the Search
        private SearchCriteria GetSearchParameters()
        {
            var searchCritria = new SearchCriteria();

              foreach (var item in lbSelectedKeywords.Items)
            {
                searchCritria.keywords.Add(item.ToString());
            }

            /* this region to be refactored /*/
			// Validate and refine the list of keywords.
            //string ontologyFilePath = GetOntologyFilePath ();
            //XmlDocument ontologyXml = new XmlDocument ();
            //ontologyXml.Load ( ontologyFilePath );
            var ontologyXml = HdSearchOntologyHelper.ReadOntologyXmlFile();  
			RefineKeywordList ( searchCritria.keywords, ontologyXml );
            /* this region to be refactored /*/
		}
```
The refactored method RefineKeywordList is flagged as red ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_10_refactoredMethodError.JPG?raw=true)

Go into: HdSearchOntologyHelper.cs

make RefineKeywordList public 
```sh
        public void RefineKeywordList(List<string> KeywordList, XmlDocument OntologyXml)
```
Now let's use this:
```sh
        var ontologyHelper = new HdSearchOntologyHelper();
        ontologyHelper.RefineKeywordList(searchCritria.keywords, ontologyXml);
```
 
 Now let's build the project ![](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/RefactorSearchControlOntologyPart2_11_buildsucceeded.JPG?raw=true)
 
 Next step is to futher refactor, and create tests