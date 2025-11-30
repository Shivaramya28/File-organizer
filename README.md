from flask import Flask, render_template, request, jsonify
import os
import shutil
import json
from pathlib import Path
from datetime import datetime
from collections import defaultdict

app = Flask(__name__)

# File extension categories
EXTENSIONS = {
    'Images': ['jpg', 'jpeg', 'png', 'gif', 'bmp', 'svg', 'ico', 'webp'],
    'Videos': ['mp4', 'avi', 'mkv', 'mov', 'wmv', 'flv', 'webm'],
    'Documents': ['pdf', 'doc', 'docx', 'txt', 'xlsx', 'xls', 'pptx', 'ppt', 'csv'],
    'Audio': ['mp3', 'wav', 'flac', 'aac', 'ogg', 'wma'],
    'Archives': ['zip', 'rar', '7z', 'tar', 'gz', 'bz2'],
    'Code': ['py', 'java', 'cpp', 'c', 'js', 'html', 'css', 'php', 'rb', 'go'],
    'Executables': ['exe', 'msi', 'apk', 'deb', 'rpm']
}

def get_category(extension):
    """Get category for a file extension"""
    ext = extension.lower().lstrip('.')
    for category, extensions in EXTENSIONS.items():
        if ext in extensions:
            return category
    return 'Others'

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/scan', methods=['POST'])
def scan_folder():
    """Scan folder and return file statistics"""
    try:
        data = request.get_json()
        folder_path = data.get('folder_path', '')
        
        if not folder_path or not os.path.exists(folder_path):
            return jsonify({'error': 'Invalid folder path'}), 400
        
        if not os.path.isdir(folder_path):
            return jsonify({'error': 'Path is not a directory'}), 400
        
        # Statistics
        file_stats = defaultdict(int)
        category_stats = defaultdict(int)
        total_files = 0
        total_size = 0
        
        # Scan directory
        for item in os.listdir(folder_path):
            item_path = os.path.join(folder_path, item)
            
            # Skip directories and metadata file
            if os.path.isfile(item_path) and item != '.organizer_metadata.json':
                total_files += 1
                
                # Get file extension
                if '.' in item:
                    ext = item.split('.')[-1].lower()
                else:
                    ext = 'no_extension'
                
                file_stats[ext] += 1
                
                # Get category
                category = get_category(ext)
                category_stats[category] += 1
                
                # Get file size
                try:
                    total_size += os.path.getsize(item_path)
                except:
                    pass
        
        # Convert size to readable format
        size_mb = round(total_size / (1024 * 1024), 2)
        
        return jsonify({
            'success': True,
            'total_files': total_files,
            'total_size_mb': size_mb,
            'file_types': dict(file_stats),
            'categories': dict(category_stats)
        })
        
    except Exception as e:
        return jsonify({'error': str(e)}), 500

@app.route('/organize', methods=['POST'])
def organize_files():
    """Organize files into category folders"""
    try:
        data = request.get_json()
        folder_path = data.get('folder_path', '')
        
        if not folder_path or not os.path.exists(folder_path):
            return jsonify({'error': 'Invalid folder path'}), 400
        
        # Metadata for restoration
        metadata = {
            'organized_at': datetime.now().isoformat(),
            'files': []
        }
        
        organized_count = 0
        
        # Get all files
        files_to_organize = []
        for item in os.listdir(folder_path):
            item_path = os.path.join(folder_path, item)
            if os.path.isfile(item_path) and item != '.organizer_metadata.json':
                files_to_organize.append(item)
        
        # Organize files
        for filename in files_to_organize:
            source_path = os.path.join(folder_path, filename)
            
            # Get category
            if '.' in filename:
                ext = filename.split('.')[-1]
            else:
                ext = 'no_extension'
            
            category = get_category(ext)
            
            # Create category folder if it doesn't exist
            category_folder = os.path.join(folder_path, category)
            os.makedirs(category_folder, exist_ok=True)
            
            # Destination path
            dest_path = os.path.join(category_folder, filename)
            
            # Handle duplicate filenames
            counter = 1
            original_dest_path = dest_path
            while os.path.exists(dest_path):
                name, extension = os.path.splitext(filename)
                new_filename = f"{name}_{counter}{extension}"
                dest_path = os.path.join(category_folder, new_filename)
                counter += 1
            
            # Move file
            try:
                shutil.move(source_path, dest_path)
                
                # Record metadata
                metadata['files'].append({
                    'original_path': filename,
                    'new_path': os.path.relpath(dest_path, folder_path),
                    'category': category
                })
                
                organized_count += 1
            except Exception as e:
                print(f"Error moving {filename}: {e}")
        
        # Save metadata
        metadata_path = os.path.join(folder_path, '.organizer_metadata.json')
        with open(metadata_path, 'w') as f:
            json.dump(metadata, f, indent=2)
        
        return jsonify({
            'success': True,
            'organized_count': organized_count,
            'message': f'Successfully organized {organized_count} files'
        })
        
    except Exception as e:
        return jsonify({'error': str(e)}), 500

@app.route('/restore', methods=['POST'])
def restore_files():
    """Restore files to original locations"""
    try:
        data = request.get_json()
        folder_path = data.get('folder_path', '')
        
        if not folder_path or not os.path.exists(folder_path):
            return jsonify({'error': 'Invalid folder path'}), 400
        
        # Check if metadata exists
        metadata_path = os.path.join(folder_path, '.organizer_metadata.json')
        if not os.path.exists(metadata_path):
            return jsonify({'error': 'No organization metadata found. Files may not have been organized by this tool.'}), 400
        
        # Load metadata
        with open(metadata_path, 'r') as f:
            metadata = json.load(f)
        
        restored_count = 0
        
        # Restore files
        for file_info in metadata['files']:
            current_path = os.path.join(folder_path, file_info['new_path'])
            original_path = os.path.join(folder_path, file_info['original_path'])
            
            if os.path.exists(current_path):
                try:
                    shutil.move(current_path, original_path)
                    restored_count += 1
                except Exception as e:
                    print(f"Error restoring {file_info['original_path']}: {e}")
        
        # Remove empty category folders
        for file_info in metadata['files']:
            category_folder = os.path.join(folder_path, file_info['category'])
            if os.path.exists(category_folder) and not os.listdir(category_folder):
                os.rmdir(category_folder)
        
        # Delete metadata file
        os.remove(metadata_path)
        
        return jsonify({
            'success': True,
            'restored_count': restored_count,
            'message': f'Successfully restored {restored_count} files'
        })
        
    except Exception as e:
        return jsonify({'error': str(e)}), 500

@app.route('/check_metadata', methods=['POST'])
def check_metadata():
    """Check if folder has organization metadata"""
    try:
        data = request.get_json()
        folder_path = data.get('folder_path', '')
        
        if not folder_path or not os.path.exists(folder_path):
            return jsonify({'has_metadata': False})
        
        metadata_path = os.path.join(folder_path, '.organizer_metadata.json')
        has_metadata = os.path.exists(metadata_path)
        
        organized_at = None
        if has_metadata:
            with open(metadata_path, 'r') as f:
                metadata = json.load(f)
                organized_at = metadata.get('organized_at', '')
        
        return jsonify({
            'has_metadata': has_metadata,
            'organized_at': organized_at
        })
        
    except Exception as e:
        return jsonify({'has_metadata': False})

if __name__ == '__main__':
    app.run(debug=True, port=5000)
