How to get started with the docker image:

Start up docconv as a server on port 8888
```bash
docker run --rm -p 8888:8888 sajari/docd docd
```

Send your first request (perhaps using a file from the test data included in this repo)
```bash
$ curl --request POST \
  --url http://localhost:8888/convert \
  --header 'Content-Type: multipart/form-data' \
  --form input=@/home/your/Downloads/sample.pptx
```

You will get something like
```json
{
	"body": "Get text from pptx\n\n\n\n\n\n\nFirst\nSecond\nThird",
	"meta": {},
	"msecs": 1,
	"error": ""
}
```
back