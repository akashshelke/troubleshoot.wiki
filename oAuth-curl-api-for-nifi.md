1. get token 

curl https://api.github.com/authorizations --user "<username>" --data '{"scopes":["gist"],"note":"Demo"}'

2. 
use it 
curl -i -H "Authorization: token f0********************************3" --request POST --data '{"description":"Created via API","public":"true","files":{"file1.txt":{"content":"Demo"}}' https://api.github.com/gists


3. verify if gist is created at 
https://gist.github.com/