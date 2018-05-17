Welcome to the CollectionsInJava wiki!

This wiki help you to guide working with collections in Java.


# Sorting a collections type in java:
We can override collections type in java to sort .
List<Map.Entry<String, Integer>> entries = new LinkedList<Map.Entry<String, Integer>>(map.entrySet());
Collections.sort(entries, new Comparator<Map.Entry<String, Integer>>() {

@Override
public int compare(Map.Entry<String, Integer> o1, Map.Entry<String, Integer> o2) {
return o1.getValue().compareTo(o2.getValue());
}
});