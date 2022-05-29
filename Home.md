Welcome to the geogps-mongo-realm-react-native wiki!



mongo realm function
1. addLocation
   
`exports = function(latlang,business_id,name){`
  `let newLocation={`
      `location: {`
    `type: "Point",`
    `coordinates: latlang`
  `},`
  `business_id: business_id,`
  `name: name`
  `}`
  `const collection=context.services.get("mongodb-atlas").db("myFirstDatabase").collection(“geocoordinates);`
  `return collection.insertOne(newLocation).then(res=>res).catch(res=>res);`

};


2. searchWithin

`exports = function(distance,latlang){`
  `/*`
    `Accessing application's values:`
    `var x = context.values.get("value_name");`

    `Accessing a mongodb service:`
    `var collection = context.services.get("mongodb-atlas").db("dbname").collection("coll_name");`
    `collection.findOne({ owner_id: context.user.id }).then((doc) => {`
      `// do something with doc`
    `});`

    `To call other named functions:`
    `var result = context.functions.execute("function_name", arg1, arg2);`

    `Try running in the console below.`
  `*/`
  `let aproximity=distance;`
  `const collection=context.services.get("mongodb-atlas").db("myFirstDatabase").collection("geocoordinates");`
  `return collection.find({location:{$near:{$maxDistance:aproximity,$geometry:{type:'Point',coordinates:latlang}}}});`
`};`







sample collection-data



`{"_id":{"$oid":"628d18fa84ed6cfee3ee8390"},"location":{"type":"Point","coordinates":[{"$numberDouble":"your latitude"},{"$numberDouble":"longitude"}]},"business_id":{"$numberLong":"7795308679"},"name":"some string"}`
