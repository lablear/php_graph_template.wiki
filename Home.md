Get the content of the JSON file using file_get_contents():

$str = file_get_contents('http://example.com/example.json/');
Now decode the JSON using json_decode():

$json = json_decode($str, true); // decode the JSON into an associative array
You have an associative array containing all the information. To figure out how to access the values you need, you can do the following:

echo '<pre>' . print_r($json, true) . '</pre>';
This will print out the contents of the array in a nice readable format. Then, you access the elements you want, like so: