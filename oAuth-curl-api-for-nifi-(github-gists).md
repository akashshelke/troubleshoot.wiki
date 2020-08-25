1. get token 

curl https://api.github.com/authorizations --user "<username>" --data '{"scopes":["gist"],"note":"Demo"}'

2. 
use it 
curl -i -H "Authorization: token f0********************************3" --request POST --data '{"description":"Created via API","public":"true","files":{"file1.txt":{"content":"Demo"}}' https://api.github.com/gists


3. verify if gist is created at 
https://gist.github.com/

####guthub curl via python
>>> import pandas
>>> import json
>>> import requests
>>> import curlify
>>> url = 'https://api.github.com/gists'
>>> headers = {'Authorization' : 'token XXXXXXXXXXXXXXXXXXXXXXX'}
>>> r = requests.post(url, headers=headers, json={"description":"Created via API","public":"true","files":{"file1.txt":{"content":"Demo"}}})
>>>print(r.status_code)
>>> print(r.text)
>>>print(curlify.to_curl(r.request))