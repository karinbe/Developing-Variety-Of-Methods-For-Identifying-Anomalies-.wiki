% Important note: the input mast contain numbers only.

rng default; % For reproducibility

% Import the data:
[~, ~, raw] = xlsread('C:\Users\bm\Desktop\matlab\table1text.xlsx','גיליון1','A2:D11');
 
% Replace non-numeric cells with 0.0:
R = cellfun(@(x) (~isnumeric(x) && ~islogical(x)) || isnan(x),raw); % Find non-numeric cells
raw(R) = {0.0}; % Replace non-numeric cells

% Create output variable:
dataAsNums = reshape([raw{:}],size(raw));

% Find out data size:
[rows, columns] = size(dataAsNums);

% Convert our data to string:
dataAsStr = '';
for i = 1:rows
    for j = 2:columns
        ascii = 65 + dataAsNums(i,j) / 10;
        if ascii < 65 % === if dataAsNums(i,j) < 0
            ascii = 65;
        elseif ascii > 90
            ascii = 90;
        end
        dataAsStr = strcat(dataAsStr,char(ascii));
    end
end
%dataAsStr = strcat(dataAsStr,'$');

% Variables for LZ78 Algorithm:
[~, dataLength] = size(dataAsStr);
dict = cell(1,dataLength); % Dictionary
currentString = '';
currentDictIndex = 1;

% LZ78 Algorithm:
for i = 1:dataLength
    currentString = strcat(currentString,dataAsStr(i));
    if ~isFound(currentString, dict, currentDictIndex) % If currentString isn't in the dictionary
        dict(currentDictIndex) = {currentString};
        currentDictIndex = currentDictIndex + 1;
        currentString = '';
    end
end

% Finall dictionary, without empty cells:
finallDict = cell(1,currentDictIndex-1);
for i = 1:currentDictIndex-1
    finallDict(i) = dict(i);
end

% Function that get string, array of strings and the size of the array
% and check if the string appears inside the array or not.
% If so, return true. Otherwise, return false.
function x = isFound(currentString, dict, currentDictIndex)
    for i = 1:currentDictIndex
        if strcmp(currentString,dict(i))
            x = true;
            return
        end
    end
    x = false;
end


V2...:


% Important note: the input mast contain numbers only.

rng default; % For reproducibility

% Import the data:
[~, ~, raw] = xlsread('C:\Users\bm\Documents\MATLAB\matlab\table1text.xlsx','גיליון1','A2:D6');
 
% Replace non-numeric cells with 0.0:
R = cellfun(@(x) (~isnumeric(x) && ~islogical(x)) || isnan(x),raw); % Find non-numeric cells
raw(R) = {0.0}; % Replace non-numeric cells

% Create output variable:
dataAsNums = reshape([raw{:}],size(raw));

% Find out data size:
[rows, columns] = size(dataAsNums);

% Quantization level -
% Convert our data to string:
dataAsStr = '';
for i = 1:rows
    for j = 2:columns
        ascii = 65 + dataAsNums(i,j) / 10;
        if ascii < 65 % === if dataAsNums(i,j) < 0
            ascii = 65;
        elseif ascii > 90
            ascii = 90;
        end
        dataAsStr = strcat(dataAsStr,char(ascii));
    end
end

%----------------------------
% alfabeto = ['A' 'B' 'C' 'D' 'E' 'F' 'G' 'H' 'I' 'J' 'K' 'L' 'M' 'N' 'O' 'P' 'Q' 'R' 'S' 'T' 'U' 'V' 'W' 'X' 'W' 'Z' ];
% stringa = dataAsStr;
% [~,~,d] = lempelZiv(alfabeto, stringa);
% disp(d);
%----------------------------

% Variables for LZ78 Algorithm:
[~, dataLength] = size(dataAsStr);
dict = cell(1,dataLength); % Dictionary
fatherLocation = zeros(1,dataLength);
currentString = '';
currentDictIndex = 1;

% Build the dictionary:
for i = 1:dataLength
    currentString = strcat(currentString,dataAsStr(i));
    index = isFound(currentString, dict, currentDictIndex);
    if index == 0 % If currentString isn't in the dictionary
        dict(currentDictIndex) = {currentString};
        currentDictIndex = currentDictIndex + 1;
        currentString = '';
    else
        fatherLocation(currentDictIndex) = index;
    end
end

% Finall dictionary, without empty cells ('dict' contains empty cells for efficiency):
dataLength = currentDictIndex - 1;
finallDict = cell(1,dataLength);
for i = 1:currentDictIndex-1
    finallDict(i) = dict(i);
end

% Build & draw the tree:
nodes = zeros(1,dataLength);
for i = 1:dataLength
    nodes(i+1) = fatherLocation(i) + 1;
end

counterSons = zeros(1,max(nodes));
for i = 1:dataLength
    counterSons(nodes(i+1)) = counterSons(nodes(i+1)) + 1;
end

lzTree = {};
for i = 1:dataLength
    value = char(finallDict(i));
    size = nodes(i+1);
    loc = findLocation(size, counterSons);
    lzTree(loc) = {value};
    counterSons(size) = counterSons(size) - 1;
end
% disp(counterSons);
%disp(nodes);
%view(lzTree);
% treeplot(nodes);
% disp(lzTree);

% -------------------------------------------------------------------------
% Function that get string, array of strings and the size of the array
% and check if the string appears inside the array or not.
% If so, return the index. Otherwise, return zero.
function fatherIndex = isFound(currentString, dict, currentDictIndex)
    for i = 1:currentDictIndex
        if strcmp(currentString,dict(i))
            fatherIndex = i;
            return
        end
    end
    fatherIndex = 0;
end
%--------------------------------------------------------------------------
function loc = findLocation(size, counterSons)
    loc = 1;
    for j = 1:size-1
        loc = loc + counterSons(j);
    end 
end
%--------------------------------------------------------------------------