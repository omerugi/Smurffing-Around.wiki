### Kmlmaker:
This class is a singleton class that will manage and builds a KML file of the game objects.

How does it work?

1. When creating the kmlmaker it will automatically initialize a Stringbuffret with the headline used in KML file.
2. initialize info using the `public void add_info(String info_of_path)` method. if not initialize the kmlmaker will make default info.
3. adding to the kml maker using the `public void add_kml(String kml_obj)` method the passing String should be in a kml like a format in so the file will work properly.
4. saving using the `public void save_kml(String filename)` method. the kmlmaker will close the file and save it under the given file name and classpath.


![giphy](https://user-images.githubusercontent.com/57187365/72687786-22eeab80-3b0a-11ea-9a9c-0c1d8f3f1fbe.gif)


![Hnet com-image (4)](https://user-images.githubusercontent.com/57187365/72687762-ce4b3080-3b09-11ea-8bed-4fc82b5bb782.gif)





