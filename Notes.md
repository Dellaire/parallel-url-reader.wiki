### Calling relative URLs via `RestTemplate`

```
@RequestMapping("value = "/test", method = RequestMethod.GET)
    public void test(HttpServletRequest req) {
    UriComponents url = ServletUriComponentsBuilder.fromServletMapping(req).path("/posting").build();
        new RestTemplate().postForLocation(url.toString(), null);
    }
```

_Source:_ https://stackoverflow.com/questions/40911455/how-to-send-post-request-to-relative-url-with-resttemplate