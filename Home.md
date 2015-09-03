Welcome to the black-widow wiki!

<h1>Overview</h1>
- Parse config file and initialize
- Simulate network and record data
- Graph data

<h2>Configuration File</h2>
- [ ] Write parser that configures host, link, and router objects.
- [ ] Configure all-pairs shortest-paths array / map.
```
   # Example config file
   NUM_HOSTS N1;
   NUM_LINKS N2;
   NUM_ROUTERS N3;
   host 1 {
       link 1 to router 1;
       behavior {
           poll host 2 every 50 sec;
       }
   };
   host 2 {
   }
   router 1 {
      link
      link 2;
   };
```

<h2>Host</h2>
```C++
class host {
    private:
        int host_id;
    public:
        void connect(); 
}
```

<h2>Link</h2>
```C++
class link {
    private:
    public:
}
```

<h2>Router</h2>
```C++
class router {
    private:
    public:
}
```






