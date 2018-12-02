JavaScript Fetch API provides a way to make requests or API calls.

**Get Request:**

```javascript
fetch('https://api-url-goes-here.com/endpoint').then(response => {
  if(response.ok){
    return response.json();
  }
  throw new Error('Request failed!');
}, networkError => {
  console.log(networkError.message);
}).then(jsonResponse => {
  return jsonResponse;
});
```