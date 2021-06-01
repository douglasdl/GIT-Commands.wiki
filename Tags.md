## Create a Tag (a = annotated; m = message)
```sh
git tag -a v1.2 -m "Bug fix version 1.2"
```

Add tag after (referring by hash)
```sh
git tag -a v1.2 -m "Bug fix version 1.2" ed5ge95
```

## Delete a tag
```sh
git tag -d v1.2
```

## List Your Tags
List only the tags
```sh
git tag
```  
  
List the tags and details
```sh
git tag -l
```

Filter by criteria and List tags 
```sh
git tag -l "v1.*"
```

  
```sh
git tag --list
```


## Show Your Tags with committed details 
```sh
git show
```  
  
```sh
git show v0.1
```

## Commit tags to Remote Server 
```sh
git push origin --tags
```  


