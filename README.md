# Tailwind CSS Playlist

1. Cover all topics
2. Code on github
3. Interview Question
4. Project Development
5. Examples
6. shorts
7. step by step guide


# what is Tailwind CSS

-  CSS framework
- Almost no need to write different CSS
- A-lot of avaliable classes for style
- Every class has work for single utility
- No need to override css
- fast development
- fast performance 

# Better than other CSS Framework ??
- Its completly depends on the requirements
- No framework is best until we do not know the requirements
- But for performance and customisations and saving time this is the one of the best framework

# How we will learn it 
- Setup ( CND , with Node & NPM )
- Basics
- Basic Page Development
- Customizing Tailwind
- Responsive UI
- Task & Project
- Interview Question
- Tailwind with React & Angular

# Pre-requisite for Tailwind CSS
- just Basic understanding of HTML & CSS


# Setup with CDN 

- cdn ( content delivery network )
- Use any code editor
- Make HTML file and write code
- Add CDN link
- Add Tailwind CSS code
- Test
- Dwonloaded Tailwind css code and use it
- what is the core princeple behind Tailwind CSS?

# Download Code Editor 
 
 - Visual Studio Code 
 - https://code.visualstudio.com/
 
 - Download depending on Platform.

# Tailwind with HTML 

- make index.html file
- install live server extension.
- Live server check instantly changes in code & show live code on github.
- right click in vs code open with live server.

- code here
   
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tailwind CSS</title>
</head>
<body>
         <h1> Hello Word </h1>
</body>
</html>


# With CDN in HTML

- go to tailwind/css website
- copy cdn link like -  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>

All code with cdn link

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <title>Tailwind CSS</title>
</head>
<body>
         <h1> Hello Word! </h1>
</body>
</html>

# Some Example with tailwind css

<body class="bg-grey-800">
         <h1 class="text-green-600 text-3xl"> Hello Word! </h1>
</body>

# with button

 <button class="bg-blue-700 text-white m-2 p-2 rounded">Click Me</button>

# with hover button

  class='hover:bg-blue-800'

  <button class="bg-blue-700 text-white m-2 p-2 rounded hover:bg-blue-800 ">Click Me</button>