MEMORY COMPRESSION STRATEGY

INTRODUCTION

The task is in the memory system module (Phase 2). The goal is to build a memory optimization and summarization system. Since the system made use of previous context to generate prompt to the LLM it made use of a large storage of memory and thus the need to remove old interactions so as to save space was required. Additionally, due to large amount of conversation history there was performance degradation as well. To optimize this need to only store relevant keywords arose. This ensures that only words required to understand context were stored.

OLD WORKFLOW

    1. PHASE 1
    
      Here we initialize and setup our system. The following variables are initialised:
      
    • A sentence transformer model
    • Dimension of our index 
    • Initialization of FAISS index as a Flat Index indexing
    • Initialization of an empty conversation history list

    
    2. PHASE 2
    
      It deals with the building of interview memory. For this a function is created to store the memory which has the current text as argument. The function performs the following steps:
       
    • Generate vector of the text
    • Format vector to ‘float-32’ data type
    • Add vector to the FAISS index
    • Append the current text to the conversation history

    
    3. PHASE 3
    
      It deals with simulation new interview question. It performs following tasks:
       
    • Ask question via the LLM
    • Take answer received from the user

    
    4. PHASE 4
    
      Here the phase deals with the retrieval of memory context. A function is used which takes a query to perform similarity search on. The number of previous context to be retrieved depends on the k value specified in the argument of the function. It performs following steps:
      
    • Check whether the FAISS index exist
    • Convert the given query to vector in order to check in database
    • Perform similarity search
    • Return result of matched indices

    
    5. PHASE 5
    
      The last phase consist of generating final AI prompt. Here a function performs this operation with the help of three arguments: the current question, current answer as well as the context retrieved in the previous phase. For this following steps performed:
      
    • Check whether context has been retrieved or not
    • If it is retrieved convert the list of contexts to a string of bullet points
    • If not then tell the user that no context exists.
    • After which we provide instructions to the LLM about what to do which consists of the context string, current question as well as intructions.
    • These instructions ensure that the candidate does not contradict themselves.
    • We return the prompt.



NEW WORKFLOW
       
    1. PHASE 1
    
      Here we initialize and setup our system. The following variables are initialised:
      
    • A sentence transformer model
    • Dimension of our index 
    • Initialization of FAISS index as a Flat Index indexing
    • Initialization of an empty conversation history list

    
    2. PHASE 2
    
      It deals with the building of interview memory. For this a function is created to store the memory which has the current text as argument. To ensure that only relevant keywords used we make use of context gem library to create a nested function. The function performs the following steps:
      
    • Use function optimise_string()
    • Generate vector of the text
    • Format vector to ‘float-32’ data type
    • Add vector to the FAISS index
    • Append the current text to the conversation history

    
    3. PHASE 3
    
      It deals with simulation new interview question. It performs following tasks:
      
    • Ask question via the LLM
    • Take answer received from the user

    
    4. PHASE 4
    
      Here the phase deals with the retrieval of memory context. A function is used which takes a query to perform similarity search on. The number of previous context to be retrieved depends on the k value specified in the argument of the function. It performs following steps:
      
    • Check whether the FAISS index exist
    • Use function optimise_string() on the query
    • Convert the given query to vector in order to check in database
    • Perform similarity search
    • Return result of matched indices

    
    5. PHASE 5
    
       The last phase consist of generating final AI prompt. Here a function performs this operation with the help of three arguments: the current question, current answer as well as the context retrieved in the previous phase. For this following steps performed:
       
    • Check whether context has been retrieved or not
    • If it is retrieved convert the list of contexts to a string of bullet points
    • If not then tell the user that no context exists.
    • After which we provide instructions to the LLM about what to do which consists of the context string, current question as well as intructions.
    • These instructions ensure that the candidate does not contradict themselves.
    • After the function as performed all its base functionalities, we check the length of our conversation history list
    • If the list has length greater than n we remove oldest interactions so as to only have n interactions saved
    • Similarly we remove the index from FAISS model
    • We return the prompt.

    

PSEUDOCODE

	function optimize_string(string)
  
	import the contextgem library
  
	define label concept with classes → [“strength”, “weakness”, “topics_covered”]
  
	attach concept to string
  
	Configure DocumentLLM with API
  
	Extract concept from document
  
	end function

