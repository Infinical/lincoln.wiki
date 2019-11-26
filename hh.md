var rr = location.search.substring(1);
if(rr)
  window.location=decodeURIComponent(rr);