<h1 align="center">DSA-LinkedList</h1>
Contains all the info, implementation and a good number of problems. 

<h2>☆ What exactly is a Linked List? </h2>

<p>Linked Lists are linear data structures that are not stored in contiguous memory locations, unlike arrays. 
Instead, each element (called node) is an object that points to another object. </p>

<h2>☆ The Anatomy of a Node</h2>

<p>Each <strong>node</strong> in a linked list consists of two main things, which are: </p>
<ul>
  <li>Data: The value of the node</li>
  <li>Next: A reference to the next node stored in memory. </li>
</ul>

<h2>☆ Types Of Linked List</h2>

<p>There are three main types of linked list, namely:</p>
<ol>
  <li>Singly Linked List</li>
    <blockquote>A node is linked to the next node in memory.</blockquote> 
  <li>Doubly Linked List</li>
  <blockquote>A node is linked to the next as well as the previous node.</blockquote> 
  <li>Circular Linked List</li> 
  <blockquote>A doubly linked list in which the start and the end node are connected.</blockquote>
</ol>

<h2>☆ How it differs from an Array?</h2>

<table>
  <tr>
    <th>Feature</th>
    <th>Array</th>
    <th>Linked List</th>
  </tr>
  <tr>
    <th>Memory</th>
    <td>Contiguous</td>
    <td>Non-Contiguous</td>
  </tr>
  <tr>
    <th>Sizing</th>
    <td>Fixed</td>
    <td>Dynamic</td>
  </tr>
  <tr>
    <th>Searching</th>
    <td>O(1) as elements can be accessed by their indices.</td>
    <td>O(n) as everytime it starts from the `head` node. </td>
  </tr>
  <tr>
    <th>Insertion</th>
    <td>O(n)</td>
    <td>O(1) as just have to adjust the pointers. </td>
  </tr>
</table>

<h2>☆ Key Terminology</h2>

<ol>
  <li>head</li>
  <blockquote>The entry point of a linked list.</blockquote>
  <li>tail</li>
  <blockquote>The last node of a linked list.</blockquote>
  <li>null</li>
  <blockquote>This pointer marks the end of the list, or simply means that there is no next node. </blockquote>
</ol>
